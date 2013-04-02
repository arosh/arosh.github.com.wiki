```scala
#include <algorithm>
#include <vector>
using namespace std;

struct UnionFind {
    vector<int> par;

    UnionFind(int v) : par(v, -1) { }

    int root(int x) {
        return par[x] < 0 ? x : par[x] = root(par[x]);
    }

    bool same(int x, int y) {
        return root(x) == root(y);
    }

    void unite(int x, int y) {
        x = root(x), y = root(y);
        if(x != y) {
            if(size(x) < size(y)) swap(x, y);
            par[x] += par[y]; par[y] = x;
        }
    }

    int size(int x) {
        return -par[root(x)];
    }
};
```