```cpp
// Lazy Segment Tree.
// Adapted from https://github.com/atcoder/ac-library/
template <typename S, S (*op)(const S&, const S&), S (*e)(), typename F,
          S (*mapping)(const F&, const S&),
          F (*composition)(const F&, const F&), F (*id)()>
struct LazySegTree {
 public:
  explicit LazySegTree(int n) : LazySegTree(vector<S>(n, e())) {}
  explicit LazySegTree(const vector<S>& v) : _n(int(v.size())) {
    log = 31 - __builtin_clz(_n);
    if ((1 << log) < _n) log++;
    size = 1 << log;
    d = vector<S>(2 * size, e());
    lz = vector<F>(size, id());
    for (int i = 0; i < _n; i++) d[size + i] = v[i];
    for (int i = size - 1; i >= 1; i--) {
      Update(i);
    }
  }

  void Set(int p, S x) {
    p += size;
    for (int i = log; i >= 1; i--) Push(p >> i);
    d[p] = x;
    for (int i = 1; i <= log; i++) Update(p >> i);
  }

  S Get(int p) {
    p += size;
    for (int i = log; i >= 1; i--) Push(p >> i);
    return d[p];
  }

  // [l, r)
  S GetRange(int l, int r) {
    if (l == r) return e();
    l += size;
    r += size;
    for (int i = log; i >= 1; i--) {
      if (((l >> i) << i) != l) Push(l >> i);
      if (((r >> i) << i) != r) Push((r - 1) >> i);
    }
    S sml = e(), smr = e();
    while (l < r) {
      if (l & 1) sml = op(sml, d[l++]);
      if (r & 1) smr = op(d[--r], smr);
      l >>= 1;
      r >>= 1;
    }
    return op(sml, smr);
  }

  void Apply(int p, F f) {
    p += size;
    for (int i = log; i >= 1; i--) Push(p >> i);
    d[p] = mapping(f, d[p]);
    for (int i = 1; i <= log; i++) Update(p >> i);
  }
  void Apply(int l, int r, F f) {
    if (l == r) return;
    l += size;
    r += size;
    for (int i = log; i >= 1; i--) {
      if (((l >> i) << i) != l) Push(l >> i);
      if (((r >> i) << i) != r) Push((r - 1) >> i);
    }
    {
      int l2 = l, r2 = r;
      while (l < r) {
        if (l & 1) ApplyAll(l++, f);
        if (r & 1) ApplyAll(--r, f);
        l >>= 1;
        r >>= 1;
      }
      l = l2;
      r = r2;
    }
    for (int i = 1; i <= log; i++) {
      if (((l >> i) << i) != l) Update(l >> i);
      if (((r >> i) << i) != r) Update((r - 1) >> i);
    }
  }

 private:
  int _n, size, log;
  vector<S> d;
  vector<F> lz;

  void Update(int k) { d[k] = op(d[2 * k], d[2 * k + 1]); }
  void ApplyAll(int k, F f) {
    d[k] = mapping(f, d[k]);
    if (k < size) lz[k] = composition(f, lz[k]);
  }
  void Push(int k) {
    ApplyAll(2 * k, lz[k]);
    ApplyAll(2 * k + 1, lz[k]);
    lz[k] = id();
  }
};
```

## Example

```cpp
struct S {
    mint a;
    int size;
};

struct F {
    mint a, b;
};

S op(const S& l, const S& r) { return S{l.a + r.a, l.size + r.size}; }
S e() { return S{0, 0}; }
S mapping(const F& l, const S& r) { return S{r.a * l.a + r.size * l.b, r.size}; }
F composition(const F& l, const F& r) { return F{r.a * l.a, r.b * l.a + l.b}; }
F id() { return F{1, 0}; }

using LazySegTreeEx = LazySegTree<S, op, e, F, mapping, composition, id>;
```