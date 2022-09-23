```cpp
template <int m>
struct ModInt {
 public:
  static constexpr int Mod() { return m; }
  static ModInt Raw(int v) {
    ModInt x;
    x._v = v;
    return x;
  }

  ModInt() : _v(0) {}
  ModInt(int v) {
    long long x = (long long)(v % (long long)(umod()));
    if (x < 0) x += umod();
    _v = (unsigned int)(x);
  }
  ModInt(long long v) {
    long long x = (long long)(v % (long long)(umod()));
    if (x < 0) x += umod();
    _v = (unsigned int)(x);
  }
  ModInt(unsigned int v) { _v = (unsigned int)(v % umod()); }

  unsigned int Val() const { return _v; }

  ModInt& operator++() {
    _v++;
    if (_v == umod()) _v = 0;
    return *this;
  }
  ModInt& operator--() {
    if (_v == 0) _v = umod();
    _v--;
    return *this;
  }
  ModInt operator++(int) {
    ModInt result = *this;
    ++*this;
    return result;
  }
  ModInt operator--(int) {
    ModInt result = *this;
    --*this;
    return result;
  }

  ModInt& operator+=(const ModInt& rhs) {
    _v += rhs._v;
    if (_v >= umod()) _v -= umod();
    return *this;
  }
  ModInt& operator-=(const ModInt& rhs) {
    _v -= rhs._v;
    if (_v >= umod()) _v += umod();
    return *this;
  }
  ModInt& operator*=(const ModInt& rhs) {
    unsigned long long z = _v;
    z *= rhs._v;
    _v = (unsigned int)(z % umod());
    return *this;
  }
  ModInt& operator/=(const ModInt& rhs) { return *this = *this * rhs.inv(); }

  ModInt operator+() const { return *this; }
  ModInt operator-() const { return ModInt() - *this; }

  ModInt Pow(long long n) const {
    ModInt x = *this, r = 1;
    while (n) {
      if (n & 1) r *= x;
      x *= x;
      n >>= 1;
    }
    return r;
  }
  ModInt Inv() const {
    int v1, v2, g;
    gcd(_v, m, v1, v2, g);
    v1 %= m;
    if (v1 < 0) v1 += m;
    return v1;
  }

  friend ModInt operator+(const ModInt& lhs, const ModInt& rhs) {
    return ModInt(lhs) += rhs;
  }
  friend ModInt operator-(const ModInt& lhs, const ModInt& rhs) {
    return ModInt(lhs) -= rhs;
  }
  friend ModInt operator*(const ModInt& lhs, const ModInt& rhs) {
    return ModInt(lhs) *= rhs;
  }
  friend ModInt operator/(const ModInt& lhs, const ModInt& rhs) {
    return ModInt(lhs) /= rhs;
  }
  friend bool operator==(const ModInt& lhs, const ModInt& rhs) {
    return lhs._v == rhs._v;
  }
  friend bool operator!=(const ModInt& lhs, const ModInt& rhs) {
    return lhs._v != rhs._v;
  }

 private:
  unsigned int _v;
  static constexpr unsigned int umod() { return m; }
  static void gcd(int a, int b, int& v1, int& v2, int& g) {
    int q = a / b;
    int r = a - q * b;
    if (r == 0) {
      g = b;
      v1 = 0;
      v2 = 1;
      return;
    }
    gcd(b, r, v2, v1, g);
    v2 -= v1 * q;
  }
};
```