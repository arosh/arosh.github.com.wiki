このファイルによると Linux 5.8 にマージされていそう。

https://github.com/torvalds/linux/commit/a5089a95d84c1e861e2d1f549ae368c8e89e3674#diff-e3c655b04e9ea43ab3c4ed6a551098ed

現時点では Linux 5.8 は正式リリースされていないので v5.8-rc7 を使うことにする。

https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.8-rc7/amd64/

以下のファイルをダウンロードしてきて `dpkg -i` する。

* linux-image-unsigned-5.8.0-050800rc7-generic_5.8.0-050800rc7.202007262231_amd64.deb
* linux-modules-5.8.0-050800rc7-generic_5.8.0-050800rc7.202007262231_amd64.deb
* linux-headers-5.8.0-050800rc7_5.8.0-050800rc7.202007262231_all.deb
* linux-headers-5.8.0-050800rc7-generic_5.8.0-050800rc7.202007262231_amd64.deb

```shell
sho_iizuka@dm-ebs:~/ebs$ fallocate -l 128M disk.img
sho_iizuka@dm-ebs:~/ebs$ sudo losetup -f disk.img
sho_iizuka@dm-ebs:~/ebs$ lsblk -t
NAME   ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE  RA WSAME
loop0          0    512      0     512     512    1 mq-deadline     256 128    0B
sda            0   4096      0    4096     512    1 none            332 128    0B
├─sda1         0   4096      0    4096     512    1 none            332 128    0B
└─sda2         0   4096      0    4096     512    1 none            332 128    0B
sho_iizuka@dm-ebs:~/ebs$ sudo mkfs.xfs -f /dev/loop0
meta-data=/dev/loop0             isize=512    agcount=4, agsize=8192 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=0, rmapbt=0, reflink=0
data     =                       bsize=4096   blocks=32768, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal log           bsize=4096   blocks=855, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
sho_iizuka@dm-ebs:~/ebs$ sudo mount /dev/loop0 /mnt/
sho_iizuka@dm-ebs:~/ebs$ ls /mnt/
sho_iizuka@dm-ebs:~/ebs$ echo "Hello, world!" | sudo tee /mnt/hello.txt
Hello, world!
sho_iizuka@dm-ebs:~/ebs$ cat /mnt/hello.txt
Hello, world!
sho_iizuka@dm-ebs:~/ebs$ sudo umount /mnt
sho_iizuka@dm-ebs:~/ebs$ sudo losetup -d /dev/loop0
sho_iizuka@dm-ebs:~/ebs$
```

```shell
sho_iizuka@dm-ebs:~/ebs$ sudo losetup --sector-size 4096 -f disk.img
sho_iizuka@dm-ebs:~/ebs$ sudo mount /dev/loop0 /mnt/
mount: /mnt: mount(2) system call failed: Function not implemented.
sho_iizuka@dm-ebs:~/ebs$ sudo dmesg | tail -n1
[  804.657310] XFS (loop0): device supports 4096 byte sectors (not 512)
sho_iizuka@dm-ebs:~/ebs$
```

```shell
sho_iizuka@dm-ebs:~/ebs$ DEV=/dev/loop0
sho_iizuka@dm-ebs:~/ebs$ echo "0 $(sudo blockdev --getsz ${DEV}) ebs ${DEV} 0 1" | sudo dmsetup create hello
sho_iizuka@dm-ebs:~/ebs$ lsblk -t
NAME    ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE  RA WSAME
loop0           0   4096      0    4096    4096    1 mq-deadline     256 128    0B
└─hello         0   4096      0    4096     512    1                 128 128    0B
sda             0   4096      0    4096     512    1 none            332 128    0B
├─sda1          0   4096      0    4096     512    1 none            332 128    0B
└─sda2          0   4096      0    4096     512    1 none            332 128    0B
sho_iizuka@dm-ebs:~/ebs$ sudo mount /dev/mapper/hello /mnt/
sho_iizuka@dm-ebs:~/ebs$ ls /mnt/
hello.txt
sho_iizuka@dm-ebs:~/ebs$ cat /mnt/hello.txt
Hello, world!
sho_iizuka@dm-ebs:~/ebs$ echo "Hello, dm-ebs!" | sudo tee /mnt/hello.txt
Hello, dm-ebs!
sho_iizuka@dm-ebs:~/ebs$ cat /mnt/hello.txt
Hello, dm-ebs!
sho_iizuka@dm-ebs:~/ebs$
```

```shell
sho_iizuka@dm-ebs:~/ebs$ fallocate -l 128M disk0.img
sho_iizuka@dm-ebs:~/ebs$ fallocate -l 128M disk1.img
sho_iizuka@dm-ebs:~/ebs$ sudo losetup -f disk0.img
sho_iizuka@dm-ebs:~/ebs$ sudo losetup --sector-size 4096 -f disk1.img
sho_iizuka@dm-ebs:~/ebs$ lsblk -t
NAME   ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE  RA WSAME
loop0          0    512      0     512     512    1 mq-deadline     256 128    0B
loop1          0   4096      0    4096    4096    1 mq-deadline     256 128    0B
sda            0   4096      0    4096     512    1 none            332 128    0B
├─sda1         0   4096      0    4096     512    1 none            332 128    0B
└─sda2         0   4096      0    4096     512    1 none            332 128    0B
sho_iizuka@dm-ebs:~/ebs$ sudo pvcreate /dev/loop0
  Physical volume "/dev/loop0" successfully created.
sho_iizuka@dm-ebs:~/ebs$ sudo vgcreate vg /dev/loop0
  Volume group "vg" successfully created
sho_iizuka@dm-ebs:~/ebs$ sudo lvcreate -l 100%FREE vg
  Logical volume "lvol0" created.
sho_iizuka@dm-ebs:~/ebs$ lsblk -t
NAME       ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE  RA WSAME
loop0              0    512      0     512     512    1 mq-deadline     256 128    0B
└─vg-lvol0         0    512      0     512     512    1                 128 128    0B
loop1              0   4096      0    4096    4096    1 mq-deadline     256 128    0B
sda                0   4096      0    4096     512    1 none            332 128    0B
├─sda1             0   4096      0    4096     512    1 none            332 128    0B
└─sda2             0   4096      0    4096     512    1 none            332 128    0B
sho_iizuka@dm-ebs:~/ebs$ sudo mkfs.xfs /dev/vg/lvol0
meta-data=/dev/vg/lvol0          isize=512    agcount=4, agsize=7936 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=0, rmapbt=0, reflink=0
data     =                       bsize=4096   blocks=31744, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal log           bsize=4096   blocks=855, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
sho_iizuka@dm-ebs:~/ebs$ sudo mount /dev/vg/lvol0 /mnt/
sho_iizuka@dm-ebs:~/ebs$ echo "Hello, world!" | sudo tee /mnt/hello.txt
Hello, world!
sho_iizuka@dm-ebs:~/ebs$ cat /mnt/hello.txt
Hello, world!
sho_iizuka@dm-ebs:~/ebs$ sudo umount /mnt
sho_iizuka@dm-ebs:~/ebs$ sudo pvcreate /dev/loop1
  Physical volume "/dev/loop1" successfully created.
sho_iizuka@dm-ebs:~/ebs$ sudo vgextend vg /dev/loop1
  Volume group "vg" successfully extended
sho_iizuka@dm-ebs:~/ebs$ lsblk -t
NAME       ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE  RA WSAME
loop0              0    512      0     512     512    1 mq-deadline     256 128    0B
└─vg-lvol0         0    512      0     512     512    1                 128 128    0B
loop1              0   4096      0    4096    4096    1 mq-deadline     256 128    0B
sda                0   4096      0    4096     512    1 none            332 128    0B
├─sda1             0   4096      0    4096     512    1 none            332 128    0B
└─sda2             0   4096      0    4096     512    1 none            332 128    0B
sho_iizuka@dm-ebs:~/ebs$ sudo lvextend -l +100%FREE vg/lvol0
  Size of logical volume vg/lvol0 changed from 124.00 MiB (31 extents) to 248.00 MiB (62 extents).
  Logical volume vg/lvol0 successfully resized.
sho_iizuka@dm-ebs:~/ebs$ lsblk -t
NAME       ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE  RA WSAME
loop0              0    512      0     512     512    1 mq-deadline     256 128    0B
└─vg-lvol0         0   4096      0    4096    4096    1                 128 128    0B
loop1              0   4096      0    4096    4096    1 mq-deadline     256 128    0B
└─vg-lvol0         0   4096      0    4096    4096    1                 128 128    0B
sda                0   4096      0    4096     512    1 none            332 128    0B
├─sda1             0   4096      0    4096     512    1 none            332 128    0B
└─sda2             0   4096      0    4096     512    1 none            332 128    0B
sho_iizuka@dm-ebs:~/ebs$ sudo mount /dev/vg/lvol0 /mnt/
mount: /mnt: mount(2) system call failed: Function not implemented.
sho_iizuka@dm-ebs:~/ebs$ sudo dmesg -T | tail -n1
[Sat Aug  1 16:29:17 2020] XFS (dm-0): device supports 4096 byte sectors (not 512)
sho_iizuka@dm-ebs:~/ebs$
```

```shell
sho_iizuka@dm-ebs:~/ebs$ DEV=/dev/vg/lvol0
sho_iizuka@dm-ebs:~/ebs$ echo "0 $(sudo blockdev --getsz ${DEV}) ebs ${DEV} 0 1" | sudo dmsetup create hello
sho_iizuka@dm-ebs:~/ebs$ lsblk -t
NAME       ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE  RA WSAME
loop0              0    512      0     512     512    1 mq-deadline     256 128    0B
└─vg-lvol0         0   4096      0    4096    4096    1                 128 128    0B
  └─hello          0   4096      0    4096     512    1                 128 128    0B
loop1              0   4096      0    4096    4096    1 mq-deadline     256 128    0B
└─vg-lvol0         0   4096      0    4096    4096    1                 128 128    0B
  └─hello          0   4096      0    4096     512    1                 128 128    0B
sda                0   4096      0    4096     512    1 none            332 128    0B
├─sda1             0   4096      0    4096     512    1 none            332 128    0B
└─sda2             0   4096      0    4096     512    1 none            332 128    0B
sho_iizuka@dm-ebs:~/ebs$ sudo mount /dev/mapper/hello /mnt/
sho_iizuka@dm-ebs:~/ebs$ cat /mnt/hello.txt
Hello, world!
sho_iizuka@dm-ebs:~/ebs$
```