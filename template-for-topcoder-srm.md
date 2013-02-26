```cpp
// For moj
#include <iostream>
#include <sstream>
#include <string>
#include <vector>
#include <stack>
#include <queue>
#include <set>
#include <map>
#include <algorithm>
#include <numeric>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <cmath>
using namespace std;
#define ALL(c) (c).begin(),(c).end()
#define REP(i,n) for(int i=0;i<(int)n;++i)
#define FOR(it,c) for(typeof((c).begin()) it=(c).begin();it!=(c).end();++it)
#define DEBUG(x) cerr<<#x<<":"<<(x)<<endl;
inline int toInt(string s){int v;istringstream i(s);i>>v;return v;}
template<class T> inline string toString(T x){ostringstream o;o<<x;return o.str();}
template<class T> void pv(T a,T b){for(T it=a;it!=b;++it)cerr<<*it<<" ";cerr<<endl;}
const int INF=(int)1e9;
const double PI=acos(-1.0),EPS=1e-10;

struct $CLASSNAME$ {
	$RC$ $METHODNAME$($METHODPARMS$) {

	}
};
$BEGINCUT$
$TESTCODE$ 

$DEFAULTMAIN$
$ENDCUT$
```