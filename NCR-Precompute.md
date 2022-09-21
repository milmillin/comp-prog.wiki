```cpp
constexpr int mod = 1000000007;
constexpr int MAX_NCR = 5050;
int ncr[MAX_NCR][MAX_NCR];
void init_ncr() {
  ncr[0][0] = 1;
  ncr[1][0] = 1;
  ncr[1][1] = 1;
  for (int i = 2; i < MAX_NCR; i++) {
    ncr[i][0] = 1;
    for (int j = 1; j <= i; j++) {
      ncr[i][j] = (ncr[i - 1][j - 1] + ncr[i - 1][j]) % mod;
    }
  }
}
```