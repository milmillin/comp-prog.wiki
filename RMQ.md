```cpp
// Range Minimum/Maximum Query (RMQ).
// Ties are broken by the index.
// Requires <numerics>.
template <typename T>
class RMQ {
 private:
  int N, B;
  vector<T> v;
  vector<vector<int>> min_idx;
  vector<vector<int>> max_idx;

  static int lvl(int x) { return 31 - __builtin_clz(x); }
  int cmb(int x, int y, bool is_max) const {  // default = min
    if (v[x] != v[y]) return ((v[x] < v[y]) != is_max) ? x : y;
    return ((x < y) != is_max) ? x : y;
  }
  int index(int l, int r, bool is_max) const {
    const auto& tab = is_max ? max_idx : min_idx;
    int d = lvl(r - l);
    return cmb(tab[d][l], tab[d][r - (1 << d)], is_max);
  }

 public:
  RMQ(const vector<T>& v_)
      : N(v_.size()),
        B(lvl(N) + 1),
        v(v_),
        min_idx(B, vector<int>(N, -1)),
        max_idx(B, vector<int>(N, -1)) {
    iota(min_idx[0].begin(), min_idx[0].end(), 0);
    iota(max_idx[0].begin(), max_idx[0].end(), 0);
    for (int i = 1; i < B; i++)
      for (int j = 0; j + (1 << i) <= N; j++) {
        min_idx[i][j] =
            cmb(min_idx[i - 1][j], min_idx[i - 1][j + (1 << (i - 1))], false);
        max_idx[i][j] =
            cmb(max_idx[i - 1][j], max_idx[i - 1][j + (1 << (i - 1))], true);
      }
  }

  // [l, r)
  int GetMinIndex(int l, int r) { return index(l, r, false); }
  int GetMaxIndex(int l, int r) { return index(l, r, true); }
  T GetMin(int l, int r) { return v[index(l, r, false)]; }
  T GetMax(int l, int r) { return v[index(l, r, true)]; }
};
```

## Long Version

```cpp
// A helper class for Range Minimum/Maximum Query (RMQ).
// Ties are broken by the index.
// Needs <cmath>.
template <class T>
class RMQ {
 private:
  int n, lvl_cnt;
  vector<T> data;
  vector<vector<int>> minIndex;
  vector<vector<int>> maxIndex;

  // You may choose your choice of log2 here
  static int _log(int w) { return (int)log2(w); }

 public:
  RMQ(const vector<T>& a)
      : n(a.size()),
        lvl_cnt(_log(n) + 1),
        data(a),
        minIndex(lvl_cnt, vector<int>(n, 0)),
        maxIndex(lvl_cnt, vector<int>(n, 0)) {
    // Base Case
    for (int i = 0; i < n; i++) {
      maxIndex[0][i] = minIndex[0][i] = i;
    }
    // General Case
    for (int lvl = 1; lvl < lvl_cnt; lvl++) {
      for (int i = 0; i < n; i++) {
        minIndex[lvl][i] = minIndex[lvl - 1][i];
        maxIndex[lvl][i] = maxIndex[lvl - 1][i];
        int pt = 1 << (lvl - 1);
        if (i + pt < n) {
          if (data[minIndex[lvl - 1][i + pt]] < data[minIndex[lvl][i]])
            minIndex[lvl][i] = minIndex[lvl - 1][i + pt];
          if (data[maxIndex[lvl - 1][i + pt]] >= data[maxIndex[lvl][i]])
            maxIndex[lvl][i] = maxIndex[lvl - 1][i + pt];
        }
      }
    }
  }

  // [l, r)
  int GetMinIndex(int l, int r) const {
    int sz = r - l;
    int m = _log(sz);
    int pt = 1 << m;
    if (pt == sz) return minIndex[m][l];
    int c1 = minIndex[m][l];
    int c2 = minIndex[m][r - pt];
    return (data[c1] <= data[c2]) ? c1 : c2;
  }

  int GetMaxIndex(int l, int r) const {
    int sz = r - l;
    int m = _log(sz);
    int pt = 1 << m;
    if (pt == sz) return maxIndex[m][l];
    int c1 = maxIndex[m][l];
    int c2 = maxIndex[m][r - pt];
    return (data[c1] > data[c2]) ? c1 : c2;
  }

  T GetMinValue(int l, int r) const { return data[GetMinIndex(l, r)]; }
  T GetMaxValue(int l, int r) const { return data[GetMaxIndex(l, r)]; }
};
```