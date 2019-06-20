systemd-analyze dot で依存関係が可視化できる。しかし Conflict の情報は不要だし矢印は横方向にしたいので以下のようなスクリプトを挟むとよい。

```
#!/bin/sh
grep -Fv -e '[color="red"]' -e '"shutdown.target"' | dot -Grankdir=RL -Tsvg
```

```
systemd-analyze dot multi-user.target cloud-init.target network.target network-online.target --require | ./systemd-dot > systemd.svg
```