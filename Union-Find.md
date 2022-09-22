```cpp
// Union Find.
// Require <numeric>
class UnionFind {
 private:
  mutable vector<int> p;
  vector<int> sz;
 public:
  UnionFind(int n) : p(n), sz(n, 1) { iota(p.begin(), p.end(), 0); }

  int GetParent(int i) const { return (p[i] == i) ? i : (p[i] = GetParent(p[i])); }
  bool IsSameSet(int i, int j) const { return GetParent(i) == GetParent(j); }
  int GetCompSize(int i) const { return sz[GetParent(i)]; }
  bool Join(int i, int j) {
    int a = GetParent(i), b = GetParent(j);
    if (a == b) return false;
    if (sz[a] > sz[b]) swap(a, b);
    p[a] = b;
    sz[b] += sz[a];
    return true;
  }
};
```