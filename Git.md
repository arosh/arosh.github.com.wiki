### 複数コミットをrevertする

`git revert --no-edit COMMIT_ID` を何回か繰り返してから `git rebase -i HEAD~NUM_COMMIT` でrevertコミットをまとめる。

http://d.hatena.ne.jp/miau/20100709/1278699637

### マージコミットをrevert

`-m 1` か `-m 2` を指定する。

http://d.hatena.ne.jp/koba04/20121122/1353512656