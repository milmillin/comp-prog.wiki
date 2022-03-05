# Full-blown Segment Tree

Supports the following operations in _O(log N)_ time:
* Point update/query
* Range update/query

```cpp
#include <cstdio>
#include <vector>
#include <algorithm>
#include <utility>
#include <climits>

using namespace std;

long long mod;

struct Node {
  // required
  struct Lazy {
    long long set;
    long long add;
    bool isSet;

    Lazy(long long _set, long long _add, bool _isSet) : set(_set), add(_add), isSet(_isSet) { }
    Lazy(): Lazy(0, 0, false) { }

    void clear() {
      set = add = 0;
      isSet = false;
    }
  };

  Lazy lazy;

  // optional
  long long sum;
  long long minimum;
  long long maximum;
  int minIndex;
  int maxIndex;

  // required
  int l;
  int r;
  Node* left;
  Node* right;

  Node(int _l, int _r) : lazy() {
    l = _l;
    r = _r;
    sum = 0;
    minimum = maximum = 0;
    minIndex = l;
    maxIndex = r - 1;
    left = right = NULL;
  }

  Node() : Node(0, 0) { }

  ~Node() {
    if (left) delete left;
    if (right) delete right;
  }

  void apply(const Lazy& operation) {
    if (operation.isSet) {
      lazy = operation;
    } else {
      lazy.add += operation.add;
    }
  }

  void combine(Node* _left, Node* _right) {
    if (_left == NULL && _right == NULL) return;
    if ((_left == NULL) != (_right == NULL)) {
      Node *remain = _left == NULL ? _right : _left;
      sum = remain -> sum;
      minimum = remain -> minimum;
      maximum = remain -> maximum;
      minIndex = remain -> minIndex;
      maxIndex = remain -> maxIndex;
    } else {
      sum = (_left -> sum + _right -> sum) % mod;
      if (_left -> minimum <= _right -> minimum) {
        minimum = _left -> minimum;
        minIndex = _left -> minIndex;
      } else {
        minimum = _right -> minimum;
        minIndex = _right -> minIndex;
      }
      if (_left -> maximum > _right -> maximum) {
        maximum = _left -> maximum;
        maxIndex = _left -> maxIndex;
      } else {
        maximum = _right -> maximum;
        maxIndex = _right -> maxIndex;
      }
    }
  }

  void combine() { combine(left, right); }

  void resolve() {
    if (lazy.isSet) {
      sum = (r - l) * lazy.set % mod;
      minimum = maximum = lazy.set;
      minIndex = l;
      maxIndex = r - 1;
    }
    sum += lazy.add * (r - l);
    sum %= mod;
    minimum += lazy.add;
    maximum += lazy.add;

    // required
    if (l + 1 != r) {
      int m = (l + r) >> 1;
      if (!left) left = new Node(l, m);
      if (!right) right = new Node(m, r);
      left -> apply(lazy);
      right -> apply(lazy);
    }
    lazy.clear();
  }
};

class SegmentTree {
  private:
    Node *root;
    int size;

    using Lazy = typename Node::Lazy;

    Node* getAtImpl(Node* cur, int l, int r, int k) {
      cur -> resolve();
      if (l + 1 == r) return cur;
      int m = (l + r) >> 1;
      if (k < m) return getAtImpl(cur -> left, l, m, k);
      return getAtImpl(cur -> right, m, r, k);
    }

    long long getRangeSum(Node* cur, int l, int r, int ll, int rr) {
      if (cur == NULL || rr <= l || ll >= r) return 0;
      cur -> resolve();
      if (ll <= l && rr >= r) return cur -> sum;
      int m = (l + r) >> 1;
      return (getRangeSum(cur -> left, l, m, ll, rr) +
          getRangeSum(cur -> right, m, r, ll, rr)) % mod;
    }

    pair<long long, int> getRangeMin(Node* cur, int l, int r, int ll, int rr) {
      if (rr <= l || ll >= r) return { LLONG_MAX, INT_MAX };
      if (cur == NULL) return {0, ll};
      cur -> resolve();
      if (ll <= l && rr >= r) return { cur -> minimum, cur -> minIndex };
      int m = (l + r) >> 1;
      return min(getRangeMin(cur -> left, l, m, ll, rr),
          getRangeMin(cur -> right, m, r, ll, rr));
    }

    pair<long long, int> getRangeMax(Node* cur, int l, int r, int ll, int rr) {
      if (rr <= l || ll >= r) return { LLONG_MIN, INT_MIN };
      if (cur == NULL) return {0 , rr - 1};
      cur -> resolve();
      if (ll <= l && rr >= r) return { cur -> maximum, cur -> maxIndex };
      int m = (l + r) >> 1;
      return max(getRangeMax(cur -> left, l, m, ll, rr),
          getRangeMax(cur -> right, m, r, ll, rr));
    }

    Node* applyRange(Node* cur, int l, int r, int ll, int rr, const Lazy &operation) {
      if (!cur) cur = new Node(l, r);
      cur -> resolve();
      if (rr <= l || ll >= r) return cur;
      if (ll <= l && rr >= r) {
        cur -> apply(operation);
        cur -> resolve();
        return cur;
      }
      int m = (l + r) >> 1;
      cur -> left = applyRange(cur -> left, l, m, ll, rr, operation);
      cur -> right = applyRange(cur -> right, m, r, ll, rr, operation);
      cur -> combine();
      return cur;
    }

  public:
    SegmentTree(int n) : root(new Node(0, n)), size(n) { }
    ~SegmentTree() { if (root) delete root; }
    const Node& getPoint(int index) { return *getAtImpl(root, 0, size, index); }
    long long getRangeSum(int left, int right) { return getRangeSum(root, 0, size, left, right); }
    pair<long long, int> getRangeMin(int left, int right) { return getRangeMin(root, 0, size, left, right); }
    pair<long long, int> getRangeMax(int left, int right) { return getRangeMax(root, 0, size, left, right); }
    void applyRange(int left, int right, const Lazy &operation) { applyRange(root, 0, size, left, right, operation); }
    void applyPoint(int index, const Lazy &operation) { applyRange(root, 0, size, index, index + 1, operation); }
};
```

# Sum-only segment tree

```cpp
#include <cstdio>
#include <vector>
#include <algorithm>
#include <utility>
#include <climits>

using namespace std;

long long mod;

struct Node {
  // required
  struct Lazy {
    long long set;
    long long add;
    bool isSet;

    Lazy(long long _set, long long _add, bool _isSet) : set(_set), add(_add), isSet(_isSet) { }
    Lazy(): Lazy(0, 0, false) { }

    void clear() {
      set = add = 0;
      isSet = false;
    }
  };

  Lazy lazy;

  // optional
  long long sum;

  // required
  int l;
  int r;
  Node* left;
  Node* right;

  Node(int _l, int _r) : lazy() {
    l = _l;
    r = _r;
    sum = 0;
    left = right = NULL;
  }

  Node() : Node(0, 0) { }

  ~Node() {
    if (left) delete left;
    if (right) delete right;
  }

  void apply(const Lazy& operation) {
    if (operation.isSet) {
      lazy = operation;
    } else {
      lazy.add += operation.add;
    }
  }

  void combine(Node* _left, Node* _right) {
    if (_left == NULL && _right == NULL) return;
    if ((_left == NULL) != (_right == NULL)) {
      Node *remain = _left == NULL ? _right : _left;
      sum = remain -> sum;
    } else {
      sum = (_left -> sum + _right -> sum) % mod;
    }
  }

  void combine() { combine(left, right); }

  void resolve() {
    if (lazy.isSet) {
      sum = (r - l) * lazy.set % mod;
    }
    sum += lazy.add * (r - l);
    sum %= mod;

    // required
    if (l + 1 != r) {
      int m = (l + r) >> 1;
      if (!left) left = new Node(l, m);
      if (!right) right = new Node(m, r);
      left -> apply(lazy);
      right -> apply(lazy);
    }
    lazy.clear();
  }
};

class SegmentTree {
  private:
    Node *root;
    int size;

    using Lazy = typename Node::Lazy;

    Node* getAtImpl(Node* cur, int l, int r, int k) {
      cur -> resolve();
      if (l + 1 == r) return cur;
      int m = (l + r) >> 1;
      if (k < m) return getAtImpl(cur -> left, l, m, k);
      return getAtImpl(cur -> right, m, r, k);
    }

    long long getRangeSum(Node* cur, int l, int r, int ll, int rr) {
      if (cur == NULL || rr <= l || ll >= r) return 0;
      cur -> resolve();
      if (ll <= l && rr >= r) return cur -> sum;
      int m = (l + r) >> 1;
      return (getRangeSum(cur -> left, l, m, ll, rr) +
          getRangeSum(cur -> right, m, r, ll, rr)) % mod;
    }

    Node* applyRange(Node* cur, int l, int r, int ll, int rr, const Lazy &operation) {
      if (!cur) cur = new Node(l, r);
      cur -> resolve();
      if (rr <= l || ll >= r) return cur;
      if (ll <= l && rr >= r) {
        cur -> apply(operation);
        cur -> resolve();
        return cur;
      }
      int m = (l + r) >> 1;
      cur -> left = applyRange(cur -> left, l, m, ll, rr, operation);
      cur -> right = applyRange(cur -> right, m, r, ll, rr, operation);
      cur -> combine();
      return cur;
    }

  public:
    SegmentTree(int n) : root(new Node(0, n)), size(n) { }
    ~SegmentTree() { if (root) delete root; }
    const Node& getPoint(int index) { return *getAtImpl(root, 0, size, index); }
    long long getRangeSum(int left, int right) { return getRangeSum(root, 0, size, left, right); }
    void applyRange(int left, int right, const Lazy &operation) { applyRange(root, 0, size, left, right, operation); }
    void applyPoint(int index, const Lazy &operation) { applyRange(root, 0, size, index, index + 1, operation); }
};
```