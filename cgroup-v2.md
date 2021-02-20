mount を見てみると分かるが、デフォルトでも cgroup v2 はマウントされている。しかし cgroup v1 と cgroup v2 で同じコントローラーを使うことはできない。よって cgroup v2 側でなにも使うことができない。

```shell
$ echo "+io" | sudo tee /sys/fs/cgroup/unified/cgroup.controllers
+io
tee: /sys/fs/cgroup/unified/cgroup.controllers: Invalid argument
$
```

```shell
sudoedit /etc/default/grub
# GRUB_CMDLINE_LINUX_DEFAULT に systemd.unified_cgroup_hierarchy=1 を追加

sudo update-grub
sudo reboot
```

これで io コントローラーが有効になった。

```shell
$ cat /sys/fs/cgroup/cgroup.controllers
cpuset cpu io memory pids rdma
$
```