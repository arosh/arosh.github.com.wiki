### 環境

* Raspberry Pi Model B+

### 有用なリンク

* [systemdの使い方](https://wiki.archlinux.org/index.php/Systemd_(%E6%97%A5%E6%9C%AC%E8%AA%9E)#systemctl_.E3.81.AE.E5.9F.BA.E6.9C.AC.E7.9A.84.E3.81.AA.E4.BD.BF.E3.81.84.E6.96.B9)
* [ビギナーズガイド](https://wiki.archlinux.org/index.php/Beginners%27_Guide_(%E6%97%A5%E6%9C%AC%E8%AA%9E))

### いままでにやったこと

* ArchLinuxをインストールした。
* SDカード全体を使うようにファイルシステムを拡張した([参考](http://raspberrypi.stackexchange.com/questions/499/how-can-i-resize-my-root-partition))。`Linux Swap`がデフォルトでは用意されていなかったり、`Linux`がExtendedなパーティションに入っていたりしてちょっとびっくりしたけど、適当に合わせた(ググればいくらでも出てくる)。
* mirror.archlinuxarm.orgのミラーがあまり早くなかったので、[このあたり](https://wiki.archlinux.org/index.php/Mirrors_(%E6%97%A5%E6%9C%AC%E8%AA%9E))を参考に日本の某研究機関のミラーに変えたらまったくアップデートできなくなった。ARM向けの情報とx86向けの情報を混同してはいけない(戒め)。ARM向けのミラーサイトは[ここ](https://github.com/archlinuxarm/PKGBUILDs/blob/master/core/pacman-mirrorlist/mirrorlist)に載っている。
* ロケールを設定した ([参考](https://wiki.archlinux.org/index.php/Beginners%27_Guide_(%E6%97%A5%E6%9C%AC%E8%AA%9E)#Locale))

デフォルトを"en_US.UTF-8"にして、ユーザ設定で日本語に設定しようかとも思ったけど、なんとなく"ja_JP.UTF-8"にしてみた。

```
# /etc/locale.gen
en_US.UTF-8 UTF-8
ja_JP.UTF-8 UTF-8
```

`locale-gen`

`localectl set-locale LANG="ja_JP.UTF-8"`

* 接続はほとんどSSHで行っているが、何かあった時のためにキーマップを設定した ([参考](https://wiki.archlinux.org/index.php/Beginners%27_Guide_(%E6%97%A5%E6%9C%AC%E8%AA%9E)#.E3.82.B3.E3.83.B3.E3.82.BD.E3.83.BC.E3.83.AB.E3.83.95.E3.82.A9.E3.83.B3.E3.83.88.E3.81.A8.E3.82.AD.E3.83.BC.E3.83.9E.E3.83.83.E3.83.97))

```
# /etc/vconsole.conf
KEYMAP=jp106
```

追記: `localectl set-keymap jp106`でも同様のことができる。

* タイムゾーンを設定した

`timedatectl set-timezone Asia/Tokyo`

* ハードウェアクロックの設定？

`hwclock -r --debug`すると`/dev/rtc`が無いと言われた。まぁそうだろう。

* ホストネームの設定

`hostnamectl set-hostname rpi`

* ユーザの作成

`man useradd`参照

```
useradd -m -G wheel arosh
passwd arosh
```

* sudoの設定

須藤さんを使うことにした([参考](https://wiki.archlinux.org/index.php/Sudo_(%E6%97%A5%E6%9C%AC%E8%AA%9E)))。

rootのターミナルログインも禁止しようかと思ったけど、[やめとけって言われた](https://wiki.archlinux.org/index.php/Sudo_(%E6%97%A5%E6%9C%AC%E8%AA%9E)#root_.E3.83.AD.E3.82.B0.E3.82.A4.E3.83.B3.E3.82.92.E7.84.A1.E5.8A.B9.E5.8C.96)のでやめた。
```
# pacman -S sudo
# EDITOR=vim visudo
%wheel ALL=(ALL) ALL
# pacman -S bash-completion
```

* SSHの設定

`/etc/ssh/sshd_config`で`PermitRootLogin`だけnoにしておいた。

* systemd関係

[polkitというのを導入するとrootでなくてもrebootできたりするらしい](https://wiki.archlinux.org/index.php/Systemd_(%E6%97%A5%E6%9C%AC%E8%AA%9E)#.E9.9B.BB.E6.BA.90.E7.AE.A1.E7.90.86)ので、導入した。なんかtimeoutして動かないんですがそれは…

追記: 再起動したら正常に使えるようになりました。

```
$ sudo pacman -S polkit
$ systemctl reboot
```