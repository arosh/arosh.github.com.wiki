http://lfsbookja.osdn.jp/10.1-ja/index.html

## 2.2. ホストシステム要件

Ubuntu 20.04 LTS で必要なパッケージは揃うのだが、唯一「/bin/sh が bash に対するシンボリックリンクまたはハードリンクである必要があります」という要件だけがデフォルトだと満たせない。

以下の方法で bash に変更することはできるのだが、公式ドキュメントによるとあまり推奨していない雰囲気である。

```shell
sudo dpkg-reconfigure dash
```

* https://unix.stackexchange.com/a/442518
* https://wiki.ubuntu.com/DashAsBinSh#My_production_system_has_broken_and_I_just_want_to_get_it_back_up.21

## 2.4. 新しいパーティションの生成

さっそく自由度が高くて困惑する。

https://suzupy.tumblr.com/post/147489073920/linux-from-scratch-%E6%96%B0%E3%81%97%E3%81%84%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%94%9F%E6%88%90%E5%A4%89%E6%95%B0-lfs%E3%81%AE%E8%A8%AD%E5%AE%9A

## 3.1. はじめに

チェックサムが合わない…

779bd6dbfcfd77d4ef964a4bacd30538  lfs-bootscripts-20210201.tar.xz

## 途中から再開する

```shell
LFS=/mnt/lfs
ROOT=/dev/sdb2
SWAP=/dev/sdb3
sudo mount -v -t ext4 $ROOT $LFS
sudo swapon -v $SWAP

sudo mount -v --bind /dev $LFS/dev
sudo mount -v --bind /dev/pts $LFS/dev/pts
sudo mount -vt proc proc $LFS/proc
sudo mount -vt sysfs sysfs $LFS/sys
sudo mount -vt tmpfs tmpfs $LFS/run

sudo chroot "$LFS" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/bin:/usr/bin:/sbin:/usr/sbin \
    /bin/bash --login +h
```

* http://lfsbookja.osdn.jp/10.1-ja/chapter02/mounting.html
* http://lfsbookja.osdn.jp/10.1-ja/chapter07/kernfs.html
* http://lfsbookja.osdn.jp/10.1-ja/chapter07/chroot.html