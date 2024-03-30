# Geometry Library

## Code

### Preamble

```cpp
#include <cmath>
#include <algorithm>
#include <vector>

constexpr double PI = 3.141592653589793238;
constexpr double EPS = 1e-12;

//////////////////////////////
//
// Helper Functions

double det(double a, double b, double c, double d) { return a * d - b * c; }
double clamp(double x, double lo, double hi) { return x < lo ? lo : x > hi ? hi : x; }

// if l <= x <= r
bool IsBetween(double x, double l, double r) {
  return std::min(l, r) <= x + EPS && x <= std::max(l, r) + EPS;
}

bool Intersect1d(double a, double b, double c, double d) {
  if (a > b) std::swap(a, b);
  if (c > d) std::swap(c, d);
  return std::max(a, c) <= std::min(b, d) + EPS;
}
```

### `Vec2` class

```cpp
struct Vec2 {
  double x, y;

  Vec2() : x(0), y(0) { }
  Vec2(double _x, double _y) : x(_x), y(_y) { }
  Vec2(double _c) : x(_c), y(_c) { }

  Vec2 operator-() const { return Vec2(-x, -y); }
  Vec2 operator-(const Vec2& r) const { return Vec2(x - r.x, y - r.y); }
  Vec2 operator+(const Vec2& r) const { return Vec2(x + r.x, y + r.y); }
  Vec2 operator/(double s) const { return Vec2(x / s, y / s); }

  bool operator<(const Vec2& r) const {
    if (x != r.x) return x < r.x;
    return y < r.y;
  }

  double dot(const Vec2& r) const { return x * r.x + y * r.y; }
  double cross(const Vec2& r) const { return x * r.y - y * r.x; }

  double norm2() const { return x * x + y * y; }
  double norm() const { return sqrt(norm2()); }

  // projection of this onto r
  double proj(const Vec2& r) const { return dot(r) / r.norm(); }

  // angle between vectors
  double angleWith(const Vec2& r) const { return acos(clamp(dot(r) / norm() / r.norm(), -1, 1)); }

  double angle() const { return atan2(y, x); }

  Vec2 perp() const { return Vec2(-y, x); }
};

Vec2 operator*(const Vec2& l, double s) { return Vec2(l.x * s, l.y * s); }
Vec2 operator*(double s, const Vec2& l) { return Vec2(l.x * s, l.y * s); }
```

### `Line` class

```cpp
// represents a 2D line ax + by + c = 0
// inv: sqrt(a * a + b * b) = 1
class Line {
  public:
    double a, b, c;

  private:
    void normalize() {
      double z = sqrt(a * a + b * b);
      if (abs(z) > EPS) {
        a /= z;
        b /= z;
        c /= z;
      }
    }

  public:
    Line() : a(0), b(1), c(0) { }
    Line(double _a, double _b, double _c) : a(_a), b(_b), c(_c) { normalize(); }

    // from y = mx + c
    Line(double _m, double _c) : a(-_m), b(1), c(-_c) { normalize(); }

    // from two points
    Line(const Vec2& p, const Vec2& q) : a(p.y - q.y), b(q.x - p.x), c(p.cross(q)) { normalize(); }

    bool intersects(const Line& r, Vec2& out_p) const {
      double zn = det(a, b, r.a, r.b);
      if (abs(zn) < EPS) return false;
      out_p.x = -det(c, b, r.c, r.b) / zn;
      out_p.y = -det(a, c, r.a, r.c) / zn;
      return true;
    }

    bool parallel(const Line& r) const {
      return abs(det(a, b, r.a, r.b)) < EPS;
    }

    bool equals(const Line& r) const {
      return abs(det(a, b, r.a, r.b)) < EPS &&
        abs(det(a, c, r.a, r.c)) < EPS &&
        abs(det(b, c, r.b, r.c)) < EPS;
    }

    // signed distance to point p
    bool dist(const Vec2& p) const {
      return a * p.x + b * p.y + c;
    }

    // closest point to p
    Vec2 closestPoint(const Vec2& p) const {
      return Vec2(b * (b * p.x - a * p.y) - a * c, a * (-b * p.x + a * p.y) - b * c);
    }
};
```

### Circle

```cpp
struct Circle {
  Vec2 ctr;
  double r;

  Circle() : ctr(), r(1) { }
  Circle(const Vec2& _ctr, double _r) : ctr(_ctr), r(_r) { }

  int intersects(const Line& l, std::vector<Vec2>& out_intersections) const {
    out_intersections.clear();
    double a = l.a;
    double b = l.b;
    double c = l.c + ctr.x * l.a + ctr.y * l.b;

    double c2 = c * c;
    double r2 = r * r;

    Vec2 p0(-a * c, -b * c);
    p0 = p0 + ctr;

    double d = r2 - c2;

    if (d < -EPS) {
      return 0;
    }
    if (abs(d) < EPS) {
      out_intersections.push_back(p0);
      return 1;
    }
    double mult = sqrt(d);
    Vec2 dir(mult * b, mult * a);

    out_intersections.push_back(p0 + dir);
    out_intersections.push_back(p0 - dir);
    return 2;
  }

  // returns the number of intersections or -1 if there are infinite
  int intersects(const Circle& o, std::vector<Vec2>& out_intersections) const {
    Vec2 dctr = o.ctr - ctr;
    out_intersections.clear();
    if (dctr.norm() < EPS) {
      if (abs(o.r - r) < EPS) return -1;
      return 0;
    }
    Line l(-2 * dctr.x, -2 * dctr.y, dctr.x * dctr.x + dctr.y * dctr.y + r * r - o.r * o.r);
    l.c -= ctr.x * l.a + ctr.y * l.b;
    return intersects(l, out_intersections);
  }

  int tangents(const Circle& o, std::vector<Line>& out_tangents) const {
    out_tangents.clear();

    Vec2 c = o.ctr - ctr;
    double z = c.norm2();
    if (z < EPS) return 0; // degenerate

    auto compute = [this, &c, z, &out_tangents](double r1, double r2) {
      double r = r2 - r1;
      double d = z - r * r;
      if (d < -EPS) return;
      d = sqrt(abs(d));
      Line l((c.x * r + c.y * d) / z, (c.y * r - c.x * d) / z, r1);
      l.c -= l.a * ctr.x + l.b * ctr.y;
      out_tangents.push_back(l);
    };

    for (int i = -1; i <= 1; i += 2) {
      for (int j = -1; j <= 1; j += 2) {
        compute(r * i, o.r * j);
      }
    }
    return out_tangents.size();
  }
};
```

## Line Segment

```cpp
// The main function intersect returns true if the segments have a non-empty
// intersection, and stores endpoints of the intersection segment in arguments
// left and right. If the answer is a single point, the values written to left
// and right will be the same.
bool SegmentIntersect(const Vec2& a, const Vec2& b, 
    const Vec2& c, const Vec2& d,
    Vec2& out_left, Vec2& out_right) {
  if (!Intersect1d(a.x, b.x, c.x, d.x) || !Intersect1d(a.y, b.y, c.y, d.y))
    return false;

  Line m(a, b);
  Line n(c, d);
  double zn = det(m.a, m.b, n.a, n.b);
  if (abs(zn) < EPS) {
    if (abs(m.dist(c)) > EPS || abs(n.dist(a)) > EPS)
      return false;
    out_left = std::max(std::min(a, b), std::min(c, d));
    out_right = std::min(std::max(a, b), std::max(c, d));
    return true;
  } else {
    out_left.x = out_right.x = -det(m.c, m.b, n.c, n.b) / zn;
    out_left.y = out_right.y = -det(m.a, m.c, n.a, n.c) / zn;
    return IsBetween(out_left.x, a.x, b.x) && IsBetween(out_left.y, a.y, b.y)
      && IsBetween(out_left.x, c.x, d.x) && IsBetween(out_left.y, c.y, d.y);
  }
}

// Finds closest point on line segment ab from point p
Vec2 ClosestPointToLineSegment(const Vec2& p, const Vec2& a, const Vec2& b) {
  Vec2 ab = b - a;
  double norm2 = ab.norm2();
  if (norm2 < EPS) return a;
  double u = (p - a).dot(ab) / norm2;
  u = std::max(std::min(u, 1.), 0.);
  return a * (1. - u) + b * u;
}
```

## Convex-Hull
Finds convex hull using Graham scan algorithm in _O(N log N)_ time.
```cpp
std::vector<Vec2> ConvexHull(const std::vector<Vec2>& pts) {
  if (pts.empty()) return std::vector<Vec2>();
  if (pts.size() == 1) return pts;
  std::vector<Vec2> m_pts = pts;

  // find bottom-left point
  for (size_t i = 1; i < m_pts.size(); i++) {
    if (m_pts[i] < m_pts[0]) std::swap(m_pts[i], m_pts[0]);
  }

  // sort by angle
  Vec2 origin = m_pts[0];
  sort(m_pts.begin() + 1, m_pts.end(), [origin](const Vec2& l, const Vec2& r)->bool {
      Vec2 pl = l - origin;
      Vec2 pr = r - origin;
      double c = pl.cross(pr);
      if (c != 0) return c > 0;
      return pl.norm2() < pr.norm2();
      });

  std::vector<Vec2> res;
  res.push_back(origin);
  res.push_back(m_pts[1]);
  for (size_t i = 2; i < m_pts.size(); i++) {
    while (res.size() > 1 &&
        (res.back() - res[res.size() - 2]).cross(m_pts[i] - res.back()) <= 0) {
      res.pop_back();
    }
    res.push_back(m_pts[i]);
  }
  return res;
}
```
