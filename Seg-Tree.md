```cpp
// Segment Tree.
// Adapted from https://github.com/atcoder/ac-library/
template <typename S, S (*op)(const S&, const S&), S (*e)()>
class SegTree {
 public:
  explicit SegTree(int n) : SegTree(vector<S>(n, e())) {}
  explicit SegTree(const vector<S>& v) : _n(int(v.size())) {
    log = 31 - __builtin_clz(_n);
    if ((1 << log) < _n) log++;
    size = 1 << log;
    d = vector<S>(2 * size, e());
    for (int i = 0; i < _n; i++) d[size + i] = v[i];
    for (int i = size - 1; i >= 1; i--) {
      Update(i);
    }
  }

  void Set(int p, const S& x) {
    p += size;
    d[p] = x;
    for (int i = 1; i <= log; i++) Update(p >> i);
  }

  S Get(int p) const { return d[p + size]; }

  // [l, r)
  S GetRange(int l, int r) const {
    S sml = e(), smr = e();
    l += size;
    r += size;
    while (l < r) {
      if (l & 1) sml = op(sml, d[l++]);
      if (r & 1) smr = op(d[--r], smr);
      l >>= 1;
      r >>= 1;
    }
    return op(sml, smr);
  }

 private:
  int _n, size, log;
  std::vector<S> d;

  void Update(int k) { d[k] = op(d[2 * k], d[2 * k + 1]); }
};
```

## Common Usage

Requires `<limits>`.

### Max
```cpp
template<typename T>
T op_max_(const T& a, const T& b) { return max(a, b); }
template<typename T>
using SegTreeMax = SegTree<T, op_max_, numeric_limits<T>::min>;
```

### Min
```cpp
template<typename T>
T op_min_(const T& a, const T& b) { return min(a, b); }
template<typename T>
using SegTreeMin = SegTree<T, op_min_, numeric_limits<T>::max>;
```

### Sum
```cpp
template<typename T>
T op_sum_(const T& a, const T& b) { return a + b; }
template<typename T>
T zero_() { return 0; }
template<typename T>
using SegTreeSum = SegTree<T, op_sum_, zero_>;
```
