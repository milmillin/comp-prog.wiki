```cpp
template <typename T>
class QS {
 private:
  vector<T> data_;

 public:
  QS(const vector<T>& data) : data_(data) {
    for (size_t i = 1; i < data_.size(); i++) {
      data_[i] += data_[i - 1];
    }
  }

  T GetSum(size_t l, size_t r) const {
    r = min(r, data_.size());
    return l == 0 ? data_[r - 1] : data_[r - 1] - data_[l - 1];
  }
  T operator[](size_t idx) const {
    return idx == 0 ? data_[0] : data_[idx] - data_[idx - 1];
  }
};
```