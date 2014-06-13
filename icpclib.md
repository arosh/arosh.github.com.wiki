### インストールするもの

```
sudo apt-get install build-essential vim-nox gedit g++ clang valgrind gdb ddd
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
# 速度が遅いときは-D_GLIBCXX_DEBUGと-gを外して-O2を付ける
CXXFLAGS=-D_GLIBCXX_DEBUG -std=c++11 -Wall -Wextra -g
```

Vimの操作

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

### 基本

```cpp
template <class T, class U>
T lexical_cast(const U& from) {
    T to;
    stringstream ss;
    ss << from; ss >> to;
    return to;
}

// iostreamが遅いときは std::ios::sync_with_stdio(false); を設定し std::endl を使わずに '\n' を使う。
// std::cin.tie(0); はあまり関係がない模様

printf("%0*d", 4, 123); // => 0123
cout << setw(4) << setfill('0') << 123 << endl; // => 0123

cout.setf(ios::fixed); cout.precision(10);
```

### STL

```cpp
// remove, unique, rotate
vector<int> v;
v.erase(remove(v.begin(), v.end()), v.end());
v.erase(unique(v.begin(), v.end()), v.end());
v.erase(v.begin() + 2);
rotate(v.begin(), v.begin() + 2, v.end());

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


## データ構造

### UnionFind

```cpp
struct UnionFind {
    vector<int> data;
    UnionFind(int v) : data(v, -1) { }
    int root(int x) {
        // < ? = の順に優先順位が高い
        return data[x] < 0 ? x : (data[x] = root(data[x]));
    }
    bool same(int x, int y) {
        return root(x) == root(y);
    }
    void merge(int x, int y) {
        x = root(x), y = root(y);
        if(x != y) {
            if(size(y) > size(x)) swap(x, y); // 例のテク
            data[x] += data[y]; data[y] = x;
        }
    }
    int size(int x) {
        return -data[root(x)];
    }
    int count_union() {
        int res = 0;
        for(int i = 0; i < (int)data.size(); i++) res += (data[i] < 0);
        return res;
    }
};
```

### BinaryIndexTree

* 区間の和、および値の更新が O(log n) で行える
* 節点はすべての値の合計を持つことになるので、桁あふれしないかどうか検討せよ (typedefしたほうがいいかも？)
* 蟻本の実装は閉区間だが、この実装は半開区間である

```cpp
struct BIT {
    int n;
    vector<int> data;
    BIT(int size) : n(size), data(size+1, 0) { }
    void add(int k, int a) {
        k++;
        while(k <= n) { data[k] += a; k += (k & -k); }
    }
    // [0, i) の和(半開区間に注意)
    int sum(int k) {
        int s = 0;
        while(k > 0) { s += data[k]; k -= (k & -k); }
        return s;
    }
    void update(int k, int a) {
        int p = sum(k + 1) - sum(k);
        add(k, -p);
        add(k, a);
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

```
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
  int src, dst, cost;
  Edge(int s, int d, int c) : src(s), dst(d), cost(c) { }
};
struct State {
  int pos, cost;
  State(int p, int c) : pos(p), cost(c) { }
  bool operator >(const State &rhs) const {
    return cost > rhs.cost;
  }
};
typedef vector<vector<Edge>> Graph;
vector<int> shortest_path(const Graph &G, int r) {
  vector<int> d(G.size(), INF);
  d[r] = 0;
  priority_queue<State, vector<State>, greater<State> > Q;
  Q.push(State(r, 0));
  while(!Q.empty()) {
    State s = Q.top(); Q.pop();
    if(s.cost > d[s.pos]) continue;
    for(const Edge &e : G[s.pos]) {
      if(d[e.dst] > d[e.src] + e.cost) {
        d[e.dst] = d[e.src] + e.cost;
        Q.push(State(e.dst, d[e.dst]));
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
const int inf = (int)1e9;

int d[MAX_N][MAX_N];
int dp[MAX_N][1 << MAX_N];

int tsp(int v, int b) {
    if(dp[v][b] != -1) return dp[v][b];
    // 全ての頂点を経由し、戻ってきた
    if(b == (1 << N) - 1 && v == 0) return 0;

    int res = inf;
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

    // @param v 頂点数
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

```cpp
struct TopologicalSort {
    const int N;
    vector<vector<int> > G;
    vector<char> used;
    vector<int> ord;
    TopologicalSort(int n) : N(n), G(n) { }

    void add_edge(int from, int to) {
        G[from].push_back(to);
    }

    void dfs(int v) {
        used[v] = true;
        for(int i : G[v]) {
            if(used[i] == false) dfs(i);
        }
        ord.push_back(v);
    }

    // ordに結果が入る
    void sort() {
        used.assign(N, false);
        ord.clear();
        for(int i = 0; i < N; i++) {
            if(used[i] == false) dfs(i);
        }
        reverse(ord.begin(), ord.end());
    }
};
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

  void init(int root) {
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

### Ford-Fulkersonのアルゴリズム

間に合ったらいいなぁ(遠い目)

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

### 最小費用流

割り当て問題 → ソートするだけだったりしませんか？

## 幾何

TODO: 三角形の五心、tangentCP

```cpp
typedef double D;
const D EPS = 1e-8;
const D INF = 1e10;
const D PI = M_PI;
int sig(D a, D b) {
    if(a < b - EPS) return -1;
    if(a > b + EPS) return +1;
    return 0;
}
struct P {
    D x, y;
    P() { }
    P(D x_, D y_) : x(x_), y(y_) { }
};
P operator +(P a, P b) { return P(a.x + b.x, a.y + b.y); }
P operator -(P a, P b) { return P(a.x - b.x, a.y - b.y); }
P operator *(P p, D s) { return P(p.x * s, p.y * s); }
bool operator <(P a, P b) {
    if(sig(a.x, b.x) != 0) return a.x < b.x;
    return a.y < b.y;
}
P vec(P from, P to) { return to - from; }
D inp(P a, P b) { return a.x*b.x + a.y*b.y; }
D outp(P a, P b) { return a.x*b.y - a.y*b.x; }
D norm(P p) { return inp(p, p); }
D abs(P p) { return sqrt(norm(p)); }
bool eq(P a, P b) { return abs(a - b) < EPS; }
D arg(P p) { return atan2(p.y, p.x); }
P rot90(P p) {
    return P(-p.y, p.x);
}
P rot(P p, D radian) {
    P q;
    q.x = cos(radian)*p.x - sin(radian)*p.y;
    q.y = sin(radian)*p.x + cos(radian)*p.y;
    return q;
}
int ccw(P a, P b, P c) {
    b = vec(a, b); c = vec(a, c);

    // a - b - c が折れ曲がるとき
    if(sig(outp(b, c), 0.0) > 0) return +1; // 反時計回り
    if(sig(outp(b, c), 0.0) < 0) return -1; // 時計回り

    // a - b - c が直線上に並ぶとき
    if(sig(inp(b, c), 0.0) < 0) return +2; // c - a - b
    if(norm(b) < norm(c))   return -2; // a - b - c
    return 0;                          // a - c - b
}
struct L {
    P a, b;
    L(P as, P bs) : a(as), b(bs) { }
};
P projection(L l, P p) { // 直線lに対する点pの写像
    P a = vec(l.a, l.b);
    P b = vec(l.a, p);
    D t = inp(b, a) / norm(a);
    return l.a + a * t;
}
P reflection(L l, P p) { // 直線lに対する点pの反射
    return p + vec(p, projection(l, p)) * 2;
}
// 線分と点
bool iSP(L s, P p) {
    return ccw(s.a, s.b, p) == 0;
}
D dSP(L s, P p) {
    P r = projection(s, p);
    if(iSP(s, r)) return abs(vec(p, r)); // 写像がs上にある
    return min(abs(vec(p, s.a)), abs(vec(p, s.b))); // 写像がs上にない
}
// 直線と点
bool iLP(L l, P p) {
    return abs(ccw(l.a, l.b, p)) != 1;
}
D dLP(L l, P p) {
    return abs(vec(p, projection(l, p)));
}
// 線分と線分
bool iSS(L s, L t) { // 端を含む
    return ccw(s.a, s.b, t.a) * ccw(s.a, s.b, t.b) <= 0 &&
           ccw(t.a, t.b, s.a) * ccw(t.a, t.b, s.b) <= 0;
}
D dSS(L s, L t) {
    if(iSS(s, t)) return 0;
    return min(min(dSP(s, t.a), dSP(s, t.b)),
               min(dSP(t, s.a), dSP(t, s.b)));
}
// 直線と直線
bool iLL(L l, L m) {
    return sig(outp(vec(l.a, l.b), vec(m.a, m.b)), 0.0) != 0 || // 平行でない
           sig(outp(vec(l.a, l.b), vec(l.a, m.a)), 0.0) == 0;   // 同じ直線
}
D dLL(L l, L m) {
    return iLL(l, m) ? 0.0 : dLP(l, m.a);
}
/* 線分に使うときはiSS(s,t)を確認すること */
P cLL(L l, L m) {
    D d = outp(vec(m.a, m.b), vec(l.a, l.b));
    return l.a + vec(l.a, l.b) * outp(vec(m.a, m.b), vec(l.a, m.b)) * (1.0 / d);
}
// 直線と線分
bool iLS(L l, L s) {
    return sig(outp(vec(l.a, l.b), vec(l.a, s.a)), 0.0) *
           sig(outp(vec(l.a, l.b), vec(l.a, s.b)), 0.0) <= 0;
}
D dLS(L l, L s) {
    if(iSS(l, s)) return 0.0;
    return min(dLP(l, s.a), dLP(l, s.b));
}

typedef vector<P> G;
P at(G g, int i) { return g[i % g.size()]; }
D areaG(G g) {
    D res = 0.0;
    for(int i = 0; i < (int)g.size(); i++) {
        res += outp(at(g, i), at(g, i + 1));
    }
    return res / 2.0;
}
// ON = 0, IN = 1, OUT = -1
int containsGP(G g, P p) {
    int side = -1;
    for(int i = 0; i < (int)g.size(); i++) {
        if(ccw(at(g, i), at(g, i + 1), p) == 0) return 0;
        P a = vec(p, at(g, i));
        P b = vec(p, at(g, i + 1));
        if(a.y > b.y) swap(a, b);
        if(sig(a.y, 0.0) <= 0 && sig(b.y, 0.0) > 0 && sig(outp(a, b), 0.0) > 0) side *= -1;
    }
    return side;
}
// 辺上の点も含めるときは ccw(..) == -1 とすること
G convex_hull(vector<P> ps) {
    int N = ps.size();
    int k = 0; // 凸包を構成する点の数
    sort(ps.begin(), ps.end());
    G res(N * 2);
    for(int i = 0; i < N; i++) {
        // 時計回りの折れ曲がりがあったら、折れ点を削除
        while(k >= 2 && ccw(res[k - 2], res[k - 1], ps[i]) <= 0) k--;
        res[k++] = ps[i];
    }
    int t = k + 1;
    // 右端は取らない (重複するから)
    // 左端は取る (重複するけど、あとから取り除いたほうが楽)
    for(int i = N - 2; i >= 0; i--) {
        while(k >= t && ccw(res[k - 2], res[k - 1], ps[i]) <= 0) k--;
        res[k++] = ps[i];
    }
    res.resize(k - 1);
    return res;
}
struct C {
    P p; D r;
    C(P p_, D r_) : p(p_), r(r_) { }
    C() { }
};

// 2点で接していることを確認すること
vector<P> cCC(C a, C b) {
  D d = abs(b.p - a.p);
  D x = (d*d + a.r*a.r - b.r*b.r) / (2*d);
  D y = sqrt(a.r*a.r - x*x);
  P v = (b.p - a.p) / d;
  vector<P> res;
  res.emplace_back(a.p + v*x + rot90(v)*y);
  res.emplace_back(a.p + v*x - rot90(v)*y);
  return res;
}
```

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

## サイコロ

もっと複雑な構造物の場合は、面の移動を配列に全列挙したほうが結果的に楽に書けるかも？

```cpp
enum FACE { TOP, BOTTOM, FRONT, BACK, LEFT, RIGHT };

template<typename T>
struct Dice {
    T var[6]; int id[6];
    Dice() {
        id[0] = TOP, id[1] = FRONT, id[2] = LEFT;
        id[3] = RIGHT, id[4] = BACK, id[5] = BOTTOM;
    }
    T& operator[] (FACE f) { return var[id[f]]; }
    const T& operator[] (FACE f) const { return var[id[f]]; }
    bool operator ==(const Dice<T>& a) const {
        const Dice<T>& b = *this;
        for(int i = 0; i < 6; i++) {
            if(a[i] != b[i]) return false;
        }
        return true;
    }
    // a -> b, b -> c, c -> d, d -> a
    void roll(FACE a, FACE b, FACE c, FACE d) {
        int value = id[d];
        id[d] = id[c], id[c] = id[b], id[b] = id[a], id[a] = value;
    }
    // FRONTがRIGHTに移動する
    void roll_r() { roll(FRONT, RIGHT, BACK, LEFT); }
    // FRONTがTOPに移動する
    void roll_u() { roll(FRONT, TOP, BACK, BOTTOM); }
    // TOP, RIGHT, BOTTOM, LEFTが時計回りに移動する
    void roll_c() { roll(TOP, RIGHT, BOTTOM, LEFT); }
    // roll_rとroll_uを交互に行いながら、毎回roll_cを4回行う
    bool eq(const Dice& d) {
        for(int k = 0; k < 6; k++) {
            for(int i = 0; i < 4; i++) {
                if(*this == d) return true;
                roll_c();
            }
            if(k % 2 == 0) roll_r();
            else roll_u();
        }
    }
};
```

## 線形代数

### ケイリー・ハミルトンの定理

正方行列Aの特性多項式をg(t)としたとき g(A)=O

### 連立一次方程式の解の存在条件

* if   rank(A) = rank(A|b) = n → 唯一解をもつ
* elif rank(A) = rank(A|b)     → 解を複数もつ
* else                         → 解なし

### 掃き出し法

TODO: いい加減にrankを実装, ランダムウォークについて追記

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

どちらかというとO(√n)の実装のほうがほしい…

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
lint powMod(lint x, lint y, lint mod) {
    lint res = 1;
    for(; y > 0; y >>= 1, (x *= x) %= mod) {
        if(y & 1) (res *= x) %= mod;
    }
    return res;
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

### 編集距離

A[i]とB[j]が異なるとき

* B[j]の前にA[i]を挿入
* B[j]をA[i]に置換
* B[i]を消す

### 分割数

N個の品物をN個以下のグループ(順番は考えない)に分けるときの分け方の数をNの分割数という。

i個の品物をj個以下に分割する方法の総数 = i個の品物をj-1個以下に分割する方法の総数 + i個の品物をj個に分割する方法の総数

参考: [Tech Tips: 分割数を考える](http://techtipshoge.blogspot.jp/2011/01/blog-post_28.html)

### カタラン数

C_n := n+1個の葉を持つ二分木の作り方の総数

## その他

### コードを書く前に

* Outputは読みましたか？
* 1つくらいはサンプルを手で解きましたか？

### 提出する前に

* オーバーフローしませんか？
* 入力はソートされていることが保証されていますか？

### 解法を思いつかない時

* 全探索は本当に無理？
* とりあえず図を書く
* 自明なことを書き出す
* おもむろにソート
* DP、フロー、数学(実はO(1))、priority_queue
* 3重ループが2重ループに落とせる系
* ボールの反射 → 鏡に映すだけ
* いもす法 (差分だけ記録しておいて、最後にシミュレート)
* 操作をたくさん行った後の何か → 操作を後ろから調べる
* 最大値の最小化 or 最小値の最大化 → 二分探索
* bool DPは無駄である
* 20! < 2^63
* 4*4000*4000(B) = 6.4(MB)

#### グラフ関係

* 問題をよく読むと → 二部グラフ、木、DAG
* 二部グラフ → |最小辺カバー| = |V| - |最大マッチング|、|最小点カバー| = |最大マッチング|
* 木 → 最小共通先祖、帰りがけ順、ダブリング ([参考](http://topcoder.g.hatena.ne.jp/iwiwi/20111205/1323099376))
* DAG → トポロジカルソート、強連結成分分解、ベルマンフォードで最長経路

#### 数学関係

* 確率、期待値 → DP、線形性、連立一次方程式
* 整数論 → 素因数分解、GCD、LCM、循環

### バグった時

#### 一般的なバグ

* 1-indexed, 0-indexed, (i, j) <-> (x, y) or (y, x)
* 開区間, 閉区間
* オーバーフロー (#define int long long & signed main)
* for文の書き間違え for(int j = 0; j < N; i++) ← REPマクロに書き換えてみる？
* コーナーケース云々言う前に、まずは問題を読みましょう

#### doubleを使う問題

* -0.000, 誤差, 
* 1.0/999999999 <=> 1.0/999999998 → 1.0*999999998 <=> 1.0*999999999 に変形

#### 幾何

* 線分は端を含むか？
* 並行, 同一の直線

#### メモ化再帰

* キャッシュの参照時に範囲外を参照している