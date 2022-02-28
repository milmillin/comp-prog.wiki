# Geometry Library

```cpp
struct vec2 {
  double x, y;

  vec2(double _x, double _y) : x(_x), y(_y) { }
  vec2(double _c) : x(_c), y(_c) { }

  vec2 operator-() const { return vec2(-x, -y); }
  vec2 operator-(const vec2& r) const { return vec2(x - r.x, y - r.y); }
  vec2 operator+(const vec2& r) const { return vec2(x + r.x, y + r.y); }
  vec2 operator/(double s) const { return vec2(x / s, y / s); }

  bool operator<(const vec2& r) const {
    if (x != r.x) return x < r.x;
    return y < r.y;
  }

  double dot(const vec2& r) const { return x * r.x + y * r.y; }
  double cross(const vec2& r) const { return x * r.y - y * r.x; }

  double norm2() const { return x * x + y * y; }
  double norm() const { return sqrt(norm2()); }

  double angle() const { return atan2(y, x); }

  vec2 perp() const { return vec2(-y, x); }
};

vec2 operator*(const vec2& l, double s) { return vec2(l.x * s, l.y * s); }
vec2 operator*(double s, const vec2& l) { return vec2(l.x * s, l.y * s); }
```