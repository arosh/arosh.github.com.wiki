```cpp
#include <vector>
#include <algorithm>

using namespace std;

#define REP(i,n) for(int i = 0; i < (int)n; ++i)
#define FOR(it,c) for(__typeof((c).begin()) it = (c).begin(); it != (c).end(); ++it)

struct Graph {
    const int V; // 頂点数
    vector<vector<int> > G, revG; // グラフの隣接リスト表現と、その逆グラフ
    vector<int> cmp; // scc()を呼ぶと、トポロジカル順序が入る

    vector<int> vs; // 帰りがけ順序
    vector<char> used; // bfs用(vector<bool>回避のためにcharにした)

    // @param v 頂点数
    Graph(int v) : V(v), G(v), revG(v), cmp(v), used(v) { }

    void add_edge(int from, int to) {
        G[from].push_back(to);
        revG[to].push_back(from);
    }

    void dfs(int v) {
        used[v] = true;
        FOR(it, G[v]) {
            int to = *it;
            if(used[to] == false) dfs(to);
        }
        vs.push_back(v);
    }

    void rdfs(int v, int k) {
        used[v] = true;
        cmp[v] = k;
        FOR(it, revG[v]) {
            int to = *it;
            if(used[to] == false) rdfs(to, k);
        }
    }

    // @return 強連結成分を潰してDAGを作ったときの頂点数
    int scc() {
        vs.clear();
        fill(used.begin(), used.end(), false);
        REP(v, V) if(used[v] == false) dfs(v);

        int k = 0;
        reverse(vs.begin(), vs.end());
        fill(used.begin(), used.end(), false);

        FOR(it, vs) if(used[*it] == false) rdfs(*it, k++);
        return k;
    }
};
```