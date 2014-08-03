### 環境

* Raspberry Pi Model B+

### いままでにやったこと

* ArchLinuxをインストールした。
* SDカード全体を使うようにファイルシステムを拡張した([参考](http://raspberrypi.stackexchange.com/questions/499/how-can-i-resize-my-root-partition))。`Linux Swap`がデフォルトでは用意されていなかったり、`Linux`がExtendedなパーティションに入っていたりしてちょっとびっくりしたけど、適当に合わせた(ググればいくらでも出てくる)。
* mirror.archlinuxarm.orgのミラーがあまり早くなかったので、日本の某研究機関のミラーに変えたらまったくアップデートできなくなった。ARM向けの情報とx86向けの情報を混同してはいけない(戒め)。ARM向けのミラーサイトは[ここ](https://github.com/archlinuxarm/PKGBUILDs/blob/master/core/pacman-mirrorlist/mirrorlist)に載っている。