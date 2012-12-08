```cpp
#include <cstdio>
#include <algorithm>
#include <queue>
#include <utility>
#include <cstring>
using namespace std;

#define mp make_pair

typedef pair<int, int> P;
struct Node {
	P a, b;
	int cnt;
	Node(P a, P b, int cnt) : a(a), b(b), cnt(cnt) {}
};

int dy[] = {0, 1, 0, -1, 0};
int dx[] = {1, 0, -1, 0, 0};

int conv(char c) {
	int ret;
	switch(c) {
		case '6': ret = 0; break;
		case '2': ret = 1; break;
		case '4': ret = 2; break;
		case '8': ret = 3; break;
		case '5': ret = 4; break;
	}
	return ret;
}

char field[20][21];

int main() {
	for(int H, W; ~scanf("%d%d", &H, &W), H || W;) {
		P a_fst, b_fst;

		for(int y = 0; y < H; y++) {
			scanf(" %s", field[y]);
			for(int x = 0; x < W; x++) {
				if(field[y][x] == 'A') {
					a_fst = mp(y, x);
					field[y][x] = '.';
				}
				if(field[y][x] == 'B') {
					b_fst = mp(y, x);
					field[y][x] = '.';
				}
			}
		}

		char goast[11];
		int gsize;
		scanf(" %s", goast);
		gsize = strlen(goast);

		queue<Node> Q;
		Q.push(Node(a_fst, b_fst, 0));

		bool done[20][20][20][20][10]; // a.y, a.x, b.y, b.x, goast_command_number
		memset(done, 0, sizeof done);

		Node answer = Node(a_fst, b_fst, -1);

		while(!Q.empty()) {
			Node now = Q.front(); Q.pop();
			P a = now.a, b = now.b;
			if(a.first == b.first && a.second == b.second) {
				answer = now;
				break;
			}
			for(int i = 0; i < 5; i++) {
				int nay = a.first + dy[i];
				int nax = a.second + dx[i];
				int nby = b.first + dy[conv(goast[now.cnt % gsize])];
				int nbx = b.second + dx[conv(goast[now.cnt % gsize])];

				if(!(0 <= nay && nay < H && 0 <= nax && nax < W)) continue;
				if(!(0 <= nby && nby < H && 0 <= nbx && nbx < W)) {
					nby = b.first;
					nbx = b.second;
				}
				if(field[nay][nax] != '#' && done[nay][nax][nby][nbx][now.cnt % gsize] == false) {
					done[nay][nax][nby][nbx][now.cnt % gsize] = true;
					Q.push(Node(mp(nay, nax), mp(nby, nbx), now.cnt + 1));
				}
			}
		}

		if(answer.cnt == -1) {
			puts("impossible");
		} else {
			printf("%d %d %d\n", answer.cnt, answer.a.first, answer.a.second);
		}
	}
	return 0;
}
```