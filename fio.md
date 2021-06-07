```shell
fio --direct=1 --ioengine=libaio --iodepth=64 --readwrite=randwrite --bs=16k --numjobs=${JOB} --directory=${DIR} --size=4g --runtime=30 --time_based --ramp_time=2s --unlink=1 --group_reporting -name=${NAME} | tee ${NAME}.log
```

- unlink が必要かどうかはよく考えて。次回の実行の最初に fallocate が走る。
- fsync_on_close と end_fsync が両方必要かも

* https://cloud.google.com/filestore/docs/performance
* https://cloud.google.com/compute/docs/disks/performance?hl=ja#benchmark_ssd_pd_perf
* https://docs.microsoft.com/ja-jp/previous-versions/azure/virtual-machines/linux/classic/optimize-mysql