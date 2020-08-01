このファイルによると Linux 5.8 にマージされていそう。

https://github.com/torvalds/linux/commit/a5089a95d84c1e861e2d1f549ae368c8e89e3674#diff-e3c655b04e9ea43ab3c4ed6a551098ed

現時点では Linux 5.8 は正式リリースされていないので v5.8-rc7 を使うことにする。

https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.8-rc7/amd64/

以下のファイルををダウンロードしてきて `dpkg -i` する。

* linux-image-unsigned-5.8.0-050800rc7-generic_5.8.0-050800rc7.202007262231_amd64.deb
* linux-modules-5.8.0-050800rc7-generic_5.8.0-050800rc7.202007262231_amd64.deb
* linux-headers-5.8.0-050800rc7_5.8.0-050800rc7.202007262231_all.deb
* linux-headers-5.8.0-050800rc7-generic_5.8.0-050800rc7.202007262231_amd64.deb

```shell
fallocate -l 128M disk.img
sudo losetup --sector-size 4096 -f disk.img
DEV=/dev/loop0
echo "0 $(sudo blockdev --getsz ${DEV}) ebs ${DEV} 0 1" | sudo dmsetup create foo
```