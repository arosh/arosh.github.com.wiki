### インストールするもの

```
sudo apt-get install build-essential vim-nox gedit g++ clang valgrind gdb
```

### .vimrc

```vim
set nu              	" number
syntax on
filetype plugin indent on
set ts=2 sw=2 sts=2 et  " tabstop shiftwidth softtabstop expandtab
set is hls ic       	" incsearch hlsearch ignorecase
set sm mat=0        	" showmatch matchtime=0

" BackSpaceでなんでも消す (たぶん不要)
set backspace=indent,eol,start
```

### Makefile

```make
CXXFLAGS=-D_GLIBCXX_DEBUG -std=c++11 -Wall -Wextra -Wshadow -g -fsanitize=address
# 速度が遅いときは-D_GLIBCXX_DEBUGを外して-O2を付ける
# -O1以上のときは，ツールによっては-fno-omit-frame-pointerが必要
# 実用的には -Woverloaded-virtual と -Wnon-virtual-dtor も付けておきたい
```

その他有用なオプション集 [1](http://stackoverflow.com/questions/5088460/flags-to-enable-thorough-and-verbose-g-warnings) [2](http://stackoverflow.com/questions/154630/recommended-gcc-warning-options-for-c) [3](http://stackoverflow.com/questions/3375697/useful-gcc-flags-for-c)

### Vimの操作

```
:make ビルドする
:cn 次のエラー箇所に移動
:cc エラーを再確認
```

### Segmentation Faultが起こったとき
```
$ g++ -g ... # デバッグシンボルを付けてコンパイル
$ gdb ./main
(gdb) r           # 実行
(gdb) bt          # backtraceを調べる
(gdb) f 3とか4とか # 関数フレームの移動
(gdb) l           # 周辺のソースコードの表示
(gdb) p x         # 変数の表示
```

#### ありがちな原因

* メモ化再帰のキャッシュの参照時に範囲外を参照している (assert入れとけ！)
* スタックオーバーフロー (巨大な静的変数, 再帰しすぎ (shared_ptrのデストラクタにも注意！), `ulimit -s`しよう)

### 基本

```cpp
template <class T, class U>
T lexical_cast(const U& from) {
    T to;
    stringstream ss;
    ss << from; ss >> to;
    return to;
}

// iostreamが遅いときは std::ios::sync_with_stdio(false); を設定し std::endl の代わりに '\n' を使う
// std::cin.tie(NULL); はあまり効果がないようが気がする

printf("%0*d", 4, 123); // => 0123
cout << setw(4) << setfill('0') << 123 << endl; // => 0123

cout.setf(ios::fixed); cout.precision(10);
```

### STL

```cpp
// remove, unique, rotate
vector<int> v = { 1, 1, 2, 3, 5 };
v.erase(remove(v.begin(), v.end(), 3), v.end());
v.erase(unique(v.begin(), v.end()), v.end());
v.erase(v.begin() + 2); // v[2]だけ消す (v.end()不要)
rotate(v.begin(), v.begin() + 2, v.end()); // v[2]が最初に来る

// mapやsetの比較関数
struct Node {
    int fst, snd;
    Node(int f, int s) : fst(f), snd(s) { }
};

struct NodeCmp {
    bool operator()(const Node& a, const Node& b) {
        if(a.fst != b.fst) return a.fst < b.fst;
        return a.snd < b.snd;
    }
};

set<Node, NodeCmp> s;

// map#[]にmap#sizeはダメ。ゼッタイ。
std::map<int, int> dict;
dict[123] = dict.size(); // dict[123] = 0 or 1
```

### 文字列の基本操作

```cpp
vector<string> splitAll(string s, string t) {
    vector<string> v;
    for(int p = 0; (p = s.find(t)) != string::npos; ) {
   	 v.push_back(s.substr(0, p));
   	 s = s.substr(p + t.size());
    }
    v.push_back(s);
    return v;
}

string replaceAll(string s, string f, string t) {
    string r;
    for(int p = 0; (p = s.find(f)) != string::npos; ) {
   	 r += s.substr(0, p) + t;
   	 s = s.substr(p + f.size());
    }
    return r + s;
}
```

### ビット操作

```cpp
__builtin_popcount(b); // (1 << 1) | (1 << 3) => 2
// 0を入れるとキケン！！！
__builtin_ctz(b);      // (1 << 1) | (1 << 3) => 1
31 - __builtin_clz(b); // (1 << 1) | (1 << 3) => 3

// unsigned long long な場合は
__builtin_popcountll();
__builtin_ctzll();
__builtin_clzll();

// 左シフトの穴埋めは0であることが保証される
// unsignedの右シフトの穴埋めは0であることが保証される
// signedの右シフトの穴埋めは0であることが保証されない

S = S & ~(1 << k); // k番目のビットの消去
S = S & -S; // 最も右の1ビット
S = -S & (S + 1); // 最も右の0ビット

// 集合の部分集合の列挙、サイズkの集合の列挙 → 蟻本のp.144に載ってるけどよく分からん
```

### 二分探索

* 答えが配列のminより小さかったりmaxより大きかったりする場合の処理は、最初と最後に番兵を仕込むと良いかも？ (INT_MINとINT_MAX)

* min(k; check(k)==True)を求めたい → check(mid)==Trueのときub=midとする(最小値→数直線のなるべく左側を知りたいから)。このときmidは答えになり得るので(lb, ub]の区間で初期化する。

* max(k; check(k)==True)を求めたい → check(mid)==Trueのときlb=midとする(最大値→数直線のなるべく右側を知りたいから)。このときmidは答えになり得るので[lb, ub)の区間で初期化する。

```cpp
int seq[5] = { 1, 2, 3, 3, 4 };

// min(k; x <= seq[k])
int lower_bound(int x) {
  // (lb, ub]
  int lb = -1, ub = 5 - 1;
  while(ub - lb > 1) {
    int mid = (lb + ub) / 2;
    if(x <= seq[mid]) {
      ub = mid;
    }
    else {
      lb = mid;
    }
  }
  return ub;
}

// min(k; x < seq[k])
int upper_bound(int x) {
  // (lb, ub]
  int lb = -1, ub = 5 - 1;
  while(ub - lb > 1) {
    int mid = (lb + ub) / 2;
    if(x < seq[mid]) {
      ub = mid;
    }
    else {
      lb = mid;
    }
  }
  return ub;
}
```

### 整数三分探索

階差数列を作り，符号が逆転する位置を探せばよいらしい ([参考](http://d.hatena.ne.jp/komiyam/20120809/1344438215))

## データ構造

### UnionFind

```cpp
struct UnionFind {
    vector<int> data;
    UnionFind(int v) : data(v, -1) { }
    int root(int x) {
        return data[x] < 0 ? x : data[x] = root(data[x]);
    }
    bool same(int x, int y) {
        return root(x) == root(y);
    }
    int size(int x) {
        return -data[root(x)];
    }
    void merge(int x, int y) {
        x = root(x), y = root(y);
        if(x != y) {
            if(size(y) > size(x)) swap(x, y);
            data[x] += data[y]; data[y] = x;
        }
    }
};
```

### BinaryIndexTree

* 区間の和、および値の更新が O(log n) で行える
* 節点はすべての値の合計を持つことになるので、桁あふれしないかどうか検討せよ (typedefしたほうがいいかも？)
* 蟻本の実装は閉区間だが、この実装は半開区間である

```cpp
struct BIT {
  int N;
  vector<int> data;
  BIT(int n) : N(n), data(n + 1, 0) { }
  void add(int a, int w) {
    ++a;
    for(int x = a; x <= N; x += x & -x) {
      data[x] += w;
    }
  }
  int sum(int a) {
    int ret = 0;
    for(int x = a; x > 0; x -= x & -x) {
      ret += data[x];
    }
    return ret;
  }
};
```


#### 区間に対するクエリ

##### add(l, r, x) // [l,r)にxを足す

```cpp
bit0.add(l, -x * l);
bit1.add(l, x);
bit0.add(r, x * r);
bit1.add(r, -x);
```

##### sum(l, r) // [l, r)の和を計算

```cpp
bit0.sum(r) + r*bit1.sum(r) - bit0.sum(l) - l*bit1.sum(l);
```

### RangeMinimumQuery

* 節点の数はN-1個
* 初期値をどうするか検討しよう(範囲外の対処をするのが嫌なので)

```cpp
const int INF = (int)1e9;
struct RMQ {
    vector<int> data;
    int N;
    RMQ(int size) {
        N = 1;
        while(N < size) N *= 2;
        data.assign(2*N - 1, INF);
    }
    // 0オリジンでk番目の要素をaに変更する
    void update(int k, int a) {
        k += N - 1; // 葉に移動
        data[k] = a;
        while(k > 0) {
            k = (k - 1)/2;
            data[k] = min(data[2*k + 1], data[2*k + 2]);
        }
    }
    // minimum [a, b)
    int minimum(int a, int b) {
        return minimum_sub(a, b, 0, 0, N);
    }
    int minimum_sub(int a, int b, int k, int l, int r) {
        if(r <= a || b <= l) return INF;
        if(a <= l && r <= b) return data[k];
        
        return min(minimum_sub(a, b, 2*k + 1, l, (l + r)/2),
                   minimum_sub(a, b, 2*k + 2, (l + r)/2, r));
    }
};
```

### StarrySkyTree

* もう平方分割で考えれば？ (N=4000ならせいぜい10倍程度しか遅くならない)

```cpp
struct SegTree {
    int N;
    vector<int64> seg_add;
    vector<int64> seg_min;
    SegTree(int size) {
        N = 1;
        while(N < size) N *= 2;
        seg_add.assign(2*N - 1, 0LL);
        seg_min.assign(2*N - 1, 0LL);
    }
    void add(int a, int b, int64 x) {
        add_sub(a, b, x, 0, 0, N);
    }
    void add_sub(int a, int b, int64 x, int k, int l, int r) {
        if(r <= a || b <= l) return;
        if(a <= l && r <= b) {
            seg_add[k] += x;
            while(k > 0) {
                k = (k - 1) / 2;
                seg_min[k] = min(seg_min[2*k + 1] + seg_add[2*k + 1],
                                 seg_min[2*k + 2] + seg_add[2*k + 2]);
            }
        }
        else {
            add_sub(a, b, x, 2*k + 1, l, (l + r)/2);
            add_sub(a, b, x, 2*k + 2, (l + r)/2, r);
        }
    }
    int64 minimum(int a, int b) {
        return minimum_sub(a, b, 0, 0, N);
    }
    int64 minimum_sub(int a, int b, int k, int l, int r) {
        if(r <= a || b <= l) return INF;
        if(a <= l && r <= b) {
            return seg_min[k] + seg_add[k];
        }
        else {
            return min(minimum_sub(a, b, 2*k + 1, l, (l + r)/2),
                       minimum_sub(a, b, 2*k + 2, (l + r)/2, r)) + seg_add[k];
        }
    }
};
```

### 平方分割

`sqrtN`の調整によって速度が結構変わる。2*sqrt(N)くらいが良い気がする。

`update`と`query`は、ブロックを覆うような場合 (Large) とブロックの内部だけの場合 (Small) の合計4通りに対応することが確かめれば合ってる気がする。

```cpp
struct SegmentArray {
  vector<int> data;
  vector<int> stat;
  SegmentArray(int n) {
    int k = (n + sqrtN - 1) / sqrtN;
    data.assign(k * sqrtN, INF);
    stat.assign(k, INF);
  }
  void update(int p, int v) {
    data[p] = v;
    int k = p / sqrtN;
    stat[k] = INF;
    for(int i = k * sqrtN; i < (k + 1) * sqrtN; ++i) {
      stat[k] = min(stat[k], data[i]);
    }
  }
  int query(int a, int b) {
    int ret = INF;
    for(int k = 0; k < sqrtN; ++k) {
      int l = k * sqrtN, r = (k + 1) * sqrtN;
      if(r <= a || b <= l) continue;
      if(a <= l && r <= b) {
        ret = min(ret, stat[k]);
        continue;
      }
      for(int i = max(a, l); i < min(b, r); ++i) {
        ret = min(ret, data[i]);
      }
    }
    return ret;
  }
};
```

## グラフ理論

### オイラー閉路・ハミルトン閉路

* すべての辺を1度だけ通る閉路 → オイラー閉路
* すべての頂点を1度だけ通る閉路 → ハミルトン閉路

### 無向グラフのオイラー路

* 始点と終点が同じ → グラフが連結で、すべての頂点の次数が偶数
* 始点と終点が異なる → グラフが連結で、始点と終点の次数が奇数で、その他は偶数

### 有向グラフのオイラー路

* 始点と終点が同じ → グラフが連結で、すべての頂点について入次数と出次数が同じ
* 始点と終点が異なる → ？

### PrimとKruskal

* Primは最小全域**木**を求めるアルゴリズム
* Kruskalは最小全域**森**を求めるアルゴリズム

### ダイクストラ法

```cpp
struct Edge {
  int to, cost;
  Edge(int to_, int cost_) : to(to_), cost(cost_) { }
};

struct State {
  int pos, cost;
  State(int pos_, int cost_) : pos(pos_), cost(cost_) { }
  bool operator <(const State &s) const {
    return cost > s.cost;
  }
};

vector<int> shortest_path(const vector<vector<Edge>> &G, const int src) {
  const int n = G.size();
  vector<int> d(n);
  fill(d.begin(), d.end(), INF);
  priority_queue<State> Q;
  Q.emplace(src, 0);
  d[src] = 0;
  while(!Q.empty()) {
    State s = Q.top(); Q.pop();
    if(s.cost > d[s.pos]) continue;
    for(Edge e : G[s.pos]) {
      if(d[e.to] > s.cost + e.cost) {
        d[e.to] = s.cost + e.cost;
        Q.emplace(e.to, d[e.to]);
      }
    }
  }
  return d;
}
```

### グラフの最短経路復元

`d[j] = d[i] + cost[i][k];` と更新された時に `prev[j] = i;` みたいなことをすればよい。蟻本p.98を参照

### ベルマンフォード法

負の辺があっても動作する。負の閉路の検出が行える。蟻本p.95を参照。

### ワーシャル-フロイド法

* `d[i][i] = 0` にしないと動作しない
* 負辺があるときはいろいろとヤバい。G[a][b]=∞, G[a][c]=∞, G[b][c]=-1みたいなときに G[a][c]=min(G[a][c],G[a][b]+G[b][c]) とやると G[a][c]<∞ となってしまうので、minをとる前に G[a][b]!=∞, G[b][c]!=∞ を確認すること！！。
* `d[i][i] < 0` になっていたら → 負の閉路が存在する

### 巡回セールスマン問題

v = 0 からはじまり、v = 0で終わるとき

```cpp
const int MAX_N = 16;
const int INF = (int)1e9;

int d[MAX_N][MAX_N];
int dp[MAX_N][1 << MAX_N];

int tsp(int v, int b) {
    if(dp[v][b] != -1) return dp[v][b];
    // 全ての頂点を経由し、戻ってきた
    if(b == (1 << N) - 1 && v == 0) return 0;

    int res = INF;
    for(int i = 0; i < N; i++) {
        if(b & (1 << i)) continue;
        res = min(res, tsp(i, b | (1 << i)) + d[v][i]);
    }
    return dp[v][b] = res;
}

int solve() {
    memset(dp, -1, sizeof(dp));
    return tsp(0, 0); // 呼び出し注意！
}
```

### 強連結成分分解

```cpp
struct Scc {
    const int V; // 頂点数
    vector<vector<int> > G, revG; // グラフの隣接リスト表現と、その逆グラフ
    vector<int> order; // scc()を呼ぶと、トポロジカル順序が入る
    vector<int> vs; // 帰りがけ順序
    vector<bool> used; // STL注意

    Scc(int v) : V(v), G(v), revG(v), order(v), used(v) { }

    void add_edge(int from, int to) {
        G[from].push_back(to);
        revG[to].push_back(from);
    }
    void dfs(int v) {
        used[v] = true;
        for(int to : G[v]) {
            if(used[to] == false) dfs(to);
        }
        vs.push_back(v);
    }
    void rdfs(int v, int k) {
        used[v] = true;
        order[v] = k;
        for(int to : revG[v]) {
            if(used[to] == false) rdfs(to, k);
        }
    }
    // @return 強連結成分を潰してDAGを作ったときの頂点数
    int compute() {
        vs.clear();
        used.assign(V, false);
        for(int i = 0; i < V; i++) {
            if(used[i] == false) dfs(i);
        }
        int k = 0;
        reverse(vs.begin(), vs.end());
        used.assign(V, false);
        for(int v : vs) {
            if(used[v] == false) rdfs(v, k++);
        }
        return k;
    }
};
```

### トポロジカルソート

O(V+E)

```cpp
vector<int> topological_sort(const vector<vector<int>> &G) {
  const int N = G.size();
  vector<int> indeg(N, 0);
  for(auto &&vs : G) {
    for(int v : vs) {
      indeg[v]++;
    }
  }
  queue<int> Q;
  for(int i = 0; i < N; ++i) {
    if(indeg[i] == 0) Q.push(i);
  }
  vector<int> ret;
  while(!Q.empty()) {
    int v = Q.front(); Q.pop();
    ret.push_back(v);
    for(int u : G[v]) {
      indeg[u]--;
      if(indeg[u] == 0) Q.push(u);
    }
  }
  return ret;
}
```

### 最小共通祖先

```cpp
struct LCA {
  int N, logN; // logN == ceil(lg(N))
  vector<vector<int>> G;
  vector<int> depth;
  // vから根の方向に2^k回登ったときのノード parent[k][v]
  vector<vector<int>> parent;

  LCA(int size) : N(size), G(size), depth(size) {
    logN = 0;
    for(int x = 1; x < N; x *= 2) logN++;
    parent.assign(max(logN, 1), vector<int>(N));
  }
  // どちらが根であってもOK
  void add_edge(int u, int v) {
    G[u].push_back(v);
    G[v].push_back(u);
  }
  void dfs(int v, int par, int dep) {
    depth[v] = dep;
    parent[0][v] = par;
    for(int next : G[v]) {
      if(next != par) dfs(next, v, dep + 1);
    }
  }
  void build(int root) {
    dfs(root, -1, 0);
    for(int k = 1; k < logN; k++) {
      for(int v = 0; v < N; v++) {
        if(parent[k - 1][v] == -1) parent[k][v] = -1;
        else parent[k][v] = parent[k - 1][parent[k - 1][v]];
      }
    }
  }
  int lca(int u, int v) {
    if(depth[u] > depth[v]) swap(u, v); // vのほうが深くなる
    // uとvの深さが同じになるまでvを根の方向に移動する
    for(int k = 0; k < logN; k++) {
      if(((depth[v] - depth[u]) >> k) & 1) {
        v = parent[k][v];
      }
    }
    if(u == v) return u;
    for(int k = logN - 1; k >= 0; k--) {
      if(parent[k][u] != parent[k][v]) {
        u = parent[k][u];
        v = parent[k][v];
      }
    }
    return parent[0][u];
  }
};
```

### 橋

```cpp
vector<pair<int, int>> bridge(const vector<vector<int>> &G) {
  const int N = G.size();
  vector<bool> vis(N, false);
  vector<int> parent(N);
  vector<int> indeg(N, 0);
  vector<int> imos(N, 0);
  stack<int> S;
  S.push(0);
  parent[0] = -1;
  while(!S.empty()) {
    int v = S.top(); S.pop();
    if(vis[v]) continue;
    vis[v] = true;
    for(int u : G[v]) {
      if(u == parent[v]) continue;
      if(vis[u]) {
        imos[v]++;
        imos[u]--;
        indeg[u]--;
      }
      else {
        parent[u] = v;
        indeg[v]++;
        S.push(u);
      }
    }
  }
  queue<int> Q;
  for(int i = 0; i < N; ++i) {
    if(indeg[i] == 0) Q.push(i);
  }
  vector<pair<int, int>> ret;
  while(!Q.empty()) {
    int v = Q.front(); Q.pop();
    if(parent[v] == -1) break;
    int u = parent[v];
    if(imos[v] == 0) ret.emplace_back(v, u);
    imos[u] += imos[v];
    indeg[u]--;
    if(indeg[u] == 0) Q.push(u);
  }
  return ret;
}
```

### LowLink

```cpp
struct LowLink {
  const int N;
  vector<vector<int>> G;
  vector<bool> vis;
  vector<int> ord, parent, low;
  LowLink(int size) : N(size), G(size), vis(size, false), ord(size), parent(size), low(size) { }
  void add(int a, int b) {
    G[a].push_back(b); G[b].push_back(a);
  }
  void dfs(int v, int &k) {
    ord[v] = low[v] = k++;
    vis[v] = true;
    for(int u : G[v]) {
      if(!vis[u]) {
        parent[u] = v;
        dfs(u, k);
        low[v] = min(low[v], low[u]);
      }
      else if(u != parent[v]) {
        low[v] = min(low[v], ord[u]);
      }
    }
  }
  void compute() {
    int k = 0;
    dfs(0, k);
  }
  vector<pair<int, int>> bridge() {
    compute();
    vector<pair<int, int>> ret;
    for(int i = 0; i < N; ++i) {
      if(ord[parent[i]] < low[i]) ret.emplace_back(parent[i], low[i]);
    }
    return ret;
  }
  vector<int> articulation() {
    compute();
    vector<int> ret;
    int c = 0;
    for(int i = 1; i < N; ++i) {
      int p = parent[i];
      if(p == 0) ++c;
      else if(ord[p] <= low[i]) ret.push_back(p);
    }
    if(c >= 2) ret.push_back(0);
    sort(ret.begin(), ret.end());
    ret.erase(unique(ret.begin(), ret.end()), ret.end());
    return ret;
  }
};
```

### 行列と木

* 自己ループ，多重辺を持たない無向グラフGにi↔jの辺があるときに(i,j)要素が1となる行列を隣接行列Aとする。A^nの(i,j)要素は長さnでi→jに行く経路数 (特に(i,i)要素は閉路)
* 行列木定理：頂点iの次数を対角要素(i,i)に持つ行列を次数行列Dとする。ラプラシアン行列L=D-Aの任意の余因子は等しく，その値は全域木の個数である ([例](http://www.wolframalpha.com/input/?i=minors%5B%7B%7B2%2C-1%2C-1%2C0%7D%2C%7B-1%2C2%2C0%2C-1%7D%2C%7B-1%2C0%2C2%2C-1%7D%2C%7B0%2C-1%2C-1%2C2%7D%7D%5D))

### Ford-Fulkersonのアルゴリズム

```cpp
const int INF = (int)1e9;

struct Edge {
  int to, cap, rev;
  Edge(int to_, int cap_, int rev_) :
    to(to_), cap(cap_), rev(rev_) { }
};

struct FordFulkerson {
  const int V;
  vector<vector<Edge> > G;
  vector<bool> used;
  FordFulkerson(int v) : V(v), G(v), used(v) { }
  void add_edge(int from, int to, int cap) {
    G[from].emplace_back(to, cap, G[to].size());
    G[to].emplace_back(from, 0, G[from].size() - 1);
  }
  int find_flow(int v, int t, int f) {
    if(v == t) return f;
    used[v] = true;
    for(Edge &e : G[v]) {
      if(used[e.to] == false && e.cap > 0) {
        int d = find_flow(e.to, t, min(f, e.cap));
        if(d > 0) {
          e.cap -= d;
          G[e.to][e.rev].cap += d;
          return d;
        }
      }
    }
    return 0;
  }
  int max_flow(int s, int t) {
    int flow = 0;
    while(true) {
      used.assign(V, false);
      int f = find_flow(s, t, INF);
      if(f == 0) return flow;
      flow += f;
    }
  }
};
```

### 二部マッチング

```cpp
struct Matching {
  int N, M;
  vector<vector<int>> G;
  vector<int> match;
  vector<bool> used;
  Matching(int n, int m) : N(n), M(m), G(n + m) {}
  void add_edge(int u, int v) {
    G[u].push_back(v);
    G[v].push_back(u);
  }
  bool dfs(int v) {
    used[v] = true;
    for (int u : G[v]) {
      int w = match[u];
      if (w < 0 || (!used[w] && dfs(w))) {
        match[v] = u;
        match[u] = v;
        return true;
      }
    }
    return false;
  }
  int match() {
    int res = 0;
    match.assign(N + M, -1);
    for (int v = 0; v < N + M; ++v) {
      if (match[v] < 0) {
        used.assign(N + M, false);
        if (dfs(v)) res++;
      }
    }
    return res;
  }
};
```

### 最小費用流

割り当て問題 → ソートするだけだったりしませんか？

### 牛ゲー

[とこはるさんの「LPとグラフと定式化」](http://tokoharu.github.io/tokoharupage/)を参照．

1. 最短経路問題を「使う辺の重みの合計を最小化」するIPとして定義する
2. 頭の良い緩和を導入してLPにする
3. 双対をとると，牛の問題になる

あんまり役に立たなさそうだが，一応変換式を載せておく

1. 主問題 `max. c'x, s.t. (1) A'x <=> b, (2) x <=> 0`
2. 双対問題 `min. b'y, s.t. (3) A'y <=> c, (4) y <=> 0`
3. (1)の不等号は(4)の不等号になる．`>=` → `<=`, `==` → 自由, `<=` → `>=`
4. (2)の不等号は(3)の不等号になる．`<=` → `<=`, 自由 → `==`, `>=` → `>=`

## 構文解析

* 本当にLL(1)？ 時間があるならBNFは書いたほうが良いですよ
* 右から読むとLL(1)のパターン

```cpp
typedef string::const_iterator iter;
int expr(iter& p);
int term(iter& p);
int factor(iter& p);
int number(iter& p);
int expr(iter& p) {
    int r = term(p);
    while(true) {
        if(*p == '+') {
            ++p;
            int rs = term(p);
            r += rs;
        }
        else if(*p == '-') {
            ++p;
            int rs = term(p);
            r -= rs;
        }
        else {
            break;
        }
    }
    return r;
}
int term(iter& p) {
    int r = factor(p);
    while(true) {
        if(*p == '*') {
            p++;
            int rs = factor(p);
            r *= rs;
        }
        else if(*p == '/') {
            p++;
            int rs = factor(p);
            r /= rs;
        }
        else {
            break;
        }
    }
    return r;
}
int factor(iter& p) {
    if(*p == '(') {
        ++p; // skip (
        int r = expr(p);
        ++p; // skip )
        return r;
    }
    return number(p);
}
int number(iter& p) {
    int r = 0;
    while(isdigit(*p)) {
        r *= 10;
        r += *p -'0';
        p++;
    }
    return r;
}
```


### ローリングハッシュ

* BASE ... 29, 53, 131, 257
* MOD ... 636094623231363827, 348051774975651917, 140814840257324803, 71777214294589669


## サイコロ

```cpp
enum FACE { TOP, FRONT, RIGHT, LEFT, BACK, BOTTOM }; // 1..6
typedef array<int, 6> Dice;
FACE tbl[6][4] = {
  { TOP, BACK, BOTTOM, FRONT },
  { TOP, RIGHT, BOTTOM, LEFT },
  { TOP, FRONT, BOTTOM, BACK },
  { TOP, LEFT, BOTTOM, RIGHT },
  { FRONT, RIGHT, BACK, LEFT },
  { FRONT, LEFT, BACK, RIGHT }
};
enum MOVE { TOP_TO_BACK, TOP_TO_RIGHT, TOP_TO_FRONT, TOP_TO_LEFT, FRONT_TO_RIGHT, FRONT_TO_LEFT };
void rotate(Dice &d, FACE t[4]) {
  int tmp = d[t[3]];
  d[t[3]] = d[t[2]]; d[t[2]] = d[t[1]]; d[t[1]] = d[t[0]]; d[t[0]] = tmp;
}
vector<Dice> generate_all(Dice dice) {
  vector<Dice> res;
  for(int i = 0; i < 6; ++i) {
    for(int j = 0; j < 4; ++j) {
      res.emplace_back(dice);
      rotate(dice, tbl[FRONT_TO_RIGHT]);
    }
    if(i % 2 == 0) rotate(dice, tbl[TOP_TO_BACK]);
    else rotate(dice, tbl[TOP_TO_RIGHT]);
  }
  return res;
}
```

## 線形代数

### ケイリー・ハミルトンの定理

正方行列Aの特性多項式をg(t)としたとき g(A)=O

### 連立一次方程式の解の存在条件

* if   rank(A) = rank(A|b) = n → 唯一解をもつ
* elif rank(A) = rank(A|b)     → 解を複数もつ
* else                         → 解なし

### 掃き出し法

* rank = 掃き出しが行えた回数
* あんまり行列について深く考えず、単に連立方程式として考えたほうが良い。
* 関心の無い部分の解については解が一様に定まるように適当に係数を入れる
* 単なるDPで解けないか？ 反復法による嘘解法を投げてみる

```cpp
bool EQ(double a, double b) { return abs(a - b) < 1e-8; }
typedef vector<double> Vec;
typedef vector<Vec> Mat;

bool solve_mat(Mat B, Vec& x) {
    const int N = B.size();

    for(int i = 0; i < N; i++) {
        int pivot = i;
        for(int r = i + 1; r < N; r++) {
            if(abs(B[r][i]) > abs(B[pivot][i])) pivot = r;
        }
        B[i].swap(B[pivot]);

        if(EQ(B[i][i], 0)) return false;
        // 本来ならば0や1になる要素の計算をサボる
        for(int j = i + 1; j < N + 1; j++) B[i][j] /= B[i][i];
        for(int r = 0; r < N; r++) {
            if(r == i) continue;
            double mul = B[r][i];
            for(int j = i + 1; j < N + 1; j++) {
                B[r][j] -= B[i][j] * mul;
            }
        }
    }

    x.resize(N);
    for(int i = 0; i < N; i++) x[i] = B[i][N];
    return true;
}
```

### 行列式

「行の入れ替えは-1倍」に気をつけながら基本変形で三角化して対角要素の積をとる

## 数値計算

### シンプソン法

```cpp
double simpson(double L, double R, int div = 1) {
  const double h = (R - L) / (2 * div);
  double s = 0.0, t = 0.0;
  for(int i = 1; i <= 2 * div - 3; i += 2) {
    s += f(L + h*i); t += f(L + h*(i + 1));
  }
  return h / 3 * (f(L) + f(R) + 4*(s + f(R - h)) + 2*t);
}
```

## 数学

### 素数

2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97

### 互いに素

* aとbが互いに素 := gcd(a,b)=1
* 整数a,bが互いに素であれば ax+by=1 を満たす整数x,yが存在する。ax+by=gcd(a,b) を満たすa,bはextgcdで求められる
* aとb1が互いに素 && aとb2が互いに素 => aとb1*b2は互いに素
* aとbが互いに素 <=> 2a-1と2b-1が互いに素
* 連続する2つの整数は互いに素 ∵gcd(n,n+1)=gcd(n,(n+1)%n)=gcd(n,1)=1

### 逆元

ax≡1 (mod m) を満たすxをaの逆元という。ax=1 (mod m) のとき ax=1+km を満たすkが存在するので、ax-km=1 となるx,kを探せば良い。

```cpp
int extgcd(int a, int b, int &x, int &y) {
  int d = a;
  if (b != 0) {
    d = extgcd(b, a % b, y, x);
    y -= (a / b) * x;
  } else {
    x = 1; y = 0;
  }
  return d;
}

int mod_inv(int a, int m) {
  int x, y;
  extgcd(a, m, x, y);
  return (m + x % m) % m;
}
```

### フェルマーの小定理

pが素数、pとnが互いに素であるとき、n^(p-1)=1 (mod p)

### オイラーのφ関数

φ(n) := i <- 1..n について gcd(n,i)==1 の個数

TODO: どちらかというとO(√n)の実装のほうがほしい… (いつかのSRM Div2 Hard. 620?)

```cpp
vector<int> euler(int n) {
    vector<int> res(++n);
    for(int i = 0; i < n; i++) res[i] = i;
    for(int i = 2; i < n; i++) {
        if(res[i] == i) {
            for(int j = i; j < n; j += i)
                res[j] = res[j]/i*(i-1);
        }
    }
    return res;
}
```

### べき剰余

x^k % m を計算する。m^2 < INT_MAX ならば桁あふれしない

```cpp
ll pow_mod(ll x, ll y) {
  ll res = 1;
  for(; y > 0; y >>= 1, (x *= x) %= MOD) {
    if(y & 1) (res *= x) %= MOD;
  }
  return res;
}
```

### 最大公約数

```cpp
ll lcm_many(const vector<ll> &v) {
  vector<int> maxexp(MAX + 1, 0);
  for(ll item : v) {
    ll s = item;
    for(ll d = 2; d * d <= s; d++) {
      int k = 0;
      while (s % d == 0) {
        s /= d;
        k++;
      }
      maxexp[d] = max(maxexp[d], k);
    }
    maxexp[s] = max(maxexp[s], 1);
  }
  ll lcm = 1;
  for (ll i = 2; i <= MAX; ++i) {
    lcm *= pow_mod(i, maxexp[i]);
    lcm %= MOD;
  }
  return lcm;
}

ll lcm1ton(const int n) {
  ll lcm = 1;
  vector<bool> vis(n + 1, false);
  for(int i = 2; i <= n; ++i) {
    if(vis[i]) continue;
    ll num = i;
    while(num * i <= n) num *= i;
    for(int j = i * i; j <= n; j += i)
      vis[j] = true;
    (lcm *= num) %= MOD;
  }
  return lcm;
}
```

### 組み合わせ

```cpp
const int MAX_N = 10;
const int MAX_K = 10;
int dp[MAX_N][MAX_K];

int comb(int n, int k) {
    if(k < 0 || k > n) return 0;
    if(n == 0) return 1;
    if(dp[n][k] > 0) return dp[n][k];

    return dp[n][k] = comb(n-1, k-1) + comb(n-1, k);
}

int main() {
    memset(dp, 0, sizeof(dp));
}
```

### Stern-Brocot木

小さい順に分数を列挙する

```cpp
void stern_brocot(int ax = 0, int ay = 1, int bx = 1, int by = 0) {
    int mx = ax + bx; // 分子
    int my = ay + by; // 分母
    // 何らかの制限をかける
    stern_brocot(ax, ay, mx, my);
    // 何かする
    stern_brocot(mx, my, bx, by);
}
```

### 期待値

* E[X] = sum(x_i*p_i)
* 期待値の和は和の期待値 E[X+Y] = E[X] + E[Y]
* XとYが独立な事象の確率変数なら E[X*Y] = E[X]*E[Y]

### Nim

石の山がN個あり、それぞれA[i]個の石を含んでいます。AliceとBobは交互に空でない山を1つ選び、そこから1つ以上の石をとります。Aliceの番からはじまり、最後の石を取ったほうが勝ちです。両者が最善を尽くした場合、勝つのはどちらですか？

* A[1] ^ A[2] ^ ... A[N] != 0 → 先手 (Alice) の勝ち
* A[1] ^ A[2] ^ ... A[N] == 0 → 後手 (Bob) の勝ち

[逆型](http://www.nakajim.net/index.php?nim#x363c88b)

## 典型DP集

* 分割数: N個の区別ができない品物をN個以下のグループ(順番は考えない)に分けるときの分け方の数 ([解説](http://techtipshoge.blogspot.jp/2011/01/blog-post_28.html))
* カタラン数: N+1個の葉を持つ二分木の作り方の総数
* `dp[i+1][j]=Σ_{k=a}^b dp[i][j-k]`みたいな形式で`O(NM^2)`のときは累積和で`O(NM)`に落とせることが多い

## その他

### コードを書く前に

* Outputは読みましたか？
* 1つくらいはサンプルを手で解きましたか？

### 提出する前に

* オーバーフローしませんか？
* 入力がソートされているといつから錯覚していた？
* メモ化してますか？

### 解法を思いつかない時

* 貪欲で解けそうでも、まずは探索解を考えること！
* 全探索は本当に無理？
* とりあえず図を書く
* 自明なことを書き出す
* 制限を緩くしてみる
* おもむろにソート
* とりあえず凸包
* DP、フロー、数学(実はO(1))
* 3重ループが2重ループに落とせる系
* ボールの反射 → 鏡に映すだけ
* 操作をたくさん行った後の何か → 操作を後ろから調べる
* bool DPは無駄である
* 20! < 2^63
* 4\*4000\*4000(B) = 6.4(MB)
* ライブラリを持っていない幾何 → 愚直に方程式をたててみるとうまくいくかも
* 何らかの制約がついた文字列なり数列 → オートマトン
* 思いつき系
  * いもす法、しゃくとり法、priority_queue、凸、単調増加、単調減少
* 枝刈り探索ｗｗｗ

#### グラフ関係

* 問題をよく読むと → 二部グラフ、木、DAG
* 二部グラフ (某本p.198)
  * |最小辺カバー(すべての頂点に接続する辺の選び方)| = |V| - |最大マッチング|
  * |最小点カバー(すべての辺に接続する頂点の選び方)| = |最大マッチング|
  * |最大安定集合| = |V| - |最大マッチング|
* 木 → LCA、オイラーツアー (配列 or 二次元プロット)、ダブリング、HL分解 ([参考](http://topcoder.g.hatena.ne.jp/iwiwi/20111205/1323099376))
* DAG → トポロジカルソート、強連結成分分解、ベルマンフォードで最長経路

#### 数学関係

* 確率、期待値
  * DP
  * 線形性 (重み*確率 … 定義に則って手で計算してみること！）
  * 漸化式を連立一次方程式にする (ランダムウォークのように)
  * nCmやnPmやn!を使って計算しなくても解ける or 使わないほうが簡単な問題のほうが多い
  * 状態遷移図を書くべし
* 整数論 → 素因数分解(倍数とか約数といった言葉に注目)、GCD、LCM、循環

### バグった時

#### 一般的なバグ

* 1-indexed, 0-indexed, (i, j) <-> (x, y) or (y, x)
* 開区間, 閉区間
* オーバーフロー (#define int long long & signed main)
* for文の書き間違え for(int j = 0; j < N; i++) ← REPマクロに書き換えてみる？
* コーナーケースを探す前に、まずは問題を読みましょう
* INFが大きすぎる or 小さすぎる

#### グラフ

* 多重辺、自己ループ、非連結

#### doubleを使う問題

* -0.000, 誤差, 
* 1.0/999999999 <=> 1.0/999999998 → 1.0*999999998 <=> 1.0*999999999 に変形

#### 幾何

* 線分は端を含むか？
* 並行, 同一の直線
* 「図形」が1点または2点で構成されている時に特別な処理が必要