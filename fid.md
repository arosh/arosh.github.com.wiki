競技プログラミング向けの完備辞書 (Fully Indexable Dictionary) です。

* uint64_tよりもuint32_tを使ったほうがほんの少し(5%程度)高速でした。1ULLとか__builtin_popcountllとか書くのが嫌なので32bitで行きましょう。
* 平方分割などのテクを使うと使用メモリを減らすことができ、CPUのキャッシュに乗ることを期待できますが、以下の実装でも240kBほどしか使用しないようだったので、軽く実装できることを優先しました
* %32 を &0x20 で代用すると5%程度高速になります。

```cpp
struct sbv {
  int size;
  int blocks;
  vector<unsigned> b;
  vector<int> s;
  sbv(int size_) {
    size = size_;
    blocks = (size + 32 - 1) / 32;
    b.assign(blocks, 0U);
    s.assign(blocks, 0U);
  }

  void set(int p) {
    b[p / 32] |= (1U << (p % 32));
  }
  void build() {
    s[0] = 0;
    for(int i = 1; i < blocks; i++) {
      s[i] = s[i - 1] + __builtin_popcount(b[i - 1]);
    }
  }
  bool access(int p) {
    return (b[p / 32] >> (p % 32)) & 1U;
  }
  int rank(int p) {
    unsigned mask = (1U << (p % 32)) - 1;
    return s[p / 32] + __builtin_popcount(b[p / 32] & mask);
  }
  int select(int x) {
    // max(k; v[k] <= x)
    // [lb, ub)
    int lb = 0, ub = blocks;
    while(ub - lb > 1) {
      int mid = (lb + ub) / 2;
      if(s[mid] <= x) {
        lb = mid;
      }
      else {
        ub = mid;
      }
    }
    int block_id = lb;
    // max(k; rank(k) <= x)
    // [lb, ub)
    lb = block_id * 32, ub = (block_id + 1) * 32;
    while(ub - lb > 1) {
      int mid = (lb + ub) / 2;
      if(rank(mid) <= x) {
        lb = mid;
      }
      else {
        ub = mid;
      }
    }
    return lb;
  }
};
```