http://lfsbookja.osdn.jp/10.1-ja/index.html

## 2.2. ホストシステム要件

Ubuntu 20.04 LTS で必要なパッケージは揃うのだが、唯一「/bin/sh が bash に対するシンボリックリンクまたはハードリンクである必要があります」という要件だけがデフォルトだと満たせない。

以下の方法で bash に変更することはできるのだが、公式ドキュメントによるとあまり推奨していない雰囲気である。

```shell
sudo dpkg-reconfigure dash
```

* https://unix.stackexchange.com/a/442518
* https://wiki.ubuntu.com/DashAsBinSh#My_production_system_has_broken_and_I_just_want_to_get_it_back_up.21