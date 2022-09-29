```cpp
// Sparse Segment Tree.
// Requires <memory>
template <typename S, S (*op)(const S&, const S&), S (*e)()>
class SparseSegTree {
 private:
  struct Node {
    S s;
    unique_ptr<Node> l, r;
    Node() : s(e()), l(nullptr), r(nullptr) {}
  };
  unique_ptr<Node> root_;
  int l_, r_;
  void SetImpl(unique_ptr<Node>& node, int l, int r, int k, const S& x) {
    if (!node) node.reset(new Node());
    if (l + 1 == r) {
      node->s = x;
    } else {
      int m = (r - l) / 2 + l;
      if (k < m)
        SetImpl(node->l, l, m, k, x);
      else
        SetImpl(node->r, m, r, k, x);
      node->s = op(node->l ? node->l->s : e(), node->r ? node->r->s : e());
    }
  }

  S GetRangeImpl(Node* node, int l, int r, int ll, int rr) const {
    if (node == nullptr) return e();
    if (ll >= r || rr <= l) return e();
    if (ll <= l && rr >= r) return node->s;
    int m = (r - l) / 2 + l;
    return op(GetRangeImpl(node->l.get(), l, m, ll, rr),
              GetRangeImpl(node->r.get(), m, r, ll, rr));
  }

  void MergeImpl(unique_ptr<Node>& node, unique_ptr<Node>& other) {
    if (!other) return;
    if (!node) {
      node.reset(other.release());
      return;
    }
    node->s = op(node->s, other->s);
    MergeImpl(node->l, other->l);
    MergeImpl(node->r, other->r);
  }

 public:
  explicit SparseSegTree(int l, int r) : l_(l), r_(r) {}
  explicit SparseSegTree(int r) : l_(0), r_(r) {}

  void Set(int p, const S& x) { SetImpl(root_, l_, r_, p, x); }
  S GetRange(int l, int r) const {
    return GetRangeImpl(root_.get(), l_, r_, l, r);
  }
  // other will be undefined
  void Merge(SparseSegTree<S, op, e>& other) {
    MergeImpl(root_, other.root_.get());
  }
};
```

## Common Usage

Requires `<limits>`.

### Max
```cpp
template<typename T>
T op_max_(const T& a, const T& b) { return max(a, b); }
template<typename T>
using SegTreeMax = SparseSegTree<T, op_max_, numeric_limits<T>::min>;
```

### Min
```cpp
template<typename T>
T op_min_(const T& a, const T& b) { return min(a, b); }
template<typename T>
using SegTreeMin = SparseSegTree<T, op_min_, numeric_limits<T>::max>;
```

### Sum
```cpp
template<typename T>
T op_sum_(const T& a, const T& b) { return a + b; }
template<typename T>
T zero_() { return 0; }
template<typename T>
using SegTreeSum = SparseSegTree<T, op_sum_, zero_>;
```

## Static Allocation

```cpp
struct S {
  // fields
};
S op(const S& a, const S& b) { /* op */ }
S e() { return S{}; }

struct Node {
  S s;
  Node* l;
  Node* r;
  Node() : s(e()), l(nullptr), r(nullptr) {}
};

// Static Allocation for Nodes
Node data_[10000010];
int data_cnt_ = 0;
Node* NewNode() { return &(data_[data_cnt_++] = Node()); }

// Sparse Segment Tree.
// Does not hold ownership of nodes.
class SparseSegTree {
 private:
  Node* root_;
  int l_, r_;
  void SetImpl(Node*& node, int l, int r, int k, const S& x) {
    if (node == nullptr) node = NewNode();
    if (l + 1 == r) {
      node->s = x;
    } else {
      int m = (r - l) / 2 + l;
      if (k < m)
        SetImpl(node->l, l, m, k, x);
      else
        SetImpl(node->r, m, r, k, x);
      node->s = op(node->l ? node->l->s : e(), node->r ? node->r->s : e());
    }
  }

  S GetRangeImpl(Node* node, int l, int r, int ll, int rr) const {
    if (node == nullptr) return e();
    if (ll >= r || rr <= l) return e();
    if (ll <= l && rr >= r) return node->s;
    int m = (r - l) / 2 + l;
    return op(GetRangeImpl(node->l, l, m, ll, rr),
              GetRangeImpl(node->r, m, r, ll, rr));
  }

  void MergeImpl(Node*& node, Node* other) {
    if (!other) return;
    if (!node) {
      node = other;
      return;
    }
    node->s = op(node->s, other->s);
    MergeImpl(node->l, other->l);
    MergeImpl(node->r, other->r);
  }

 public:
  explicit SparseSegTree(int l, int r) : l_(l), r_(r) {}
  explicit SparseSegTree(int r) : l_(0), r_(r) {}

  void Set(int p, const S& x) { SetImpl(root_, l_, r_, p, x); }
  S GetRange(int l, int r) const {
    return GetRangeImpl(root_, l_, r_, l, r);
  }
  // other will be undefined
  void Merge(SparseSegTree& other) {
    MergeImpl(root_, other.root_);
  }
};
```