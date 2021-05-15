```
# --call-graph を付けると -g も有効になる
# -T はタイムスタンプなので FlameGraph 用途なら不要かも
OUT="$(date +'%Y%m%dT%H%M%S').perf"
sudo perf record -ag -F 99 -T -o "${OUT}" --call-graph dwarf -- sleep 10
sudo perf script -i "${OUT}" | ~/workspace/FlameGraph/stackcollapse-perf.pl | ~/workspace/FlameGraph/flamegraph.pl > "${OUT%.perf}.svg"
```

https://qiita.com/k0kubun/items/b094c4b9bd4fe0027a48

## FlameGraph でメモリリークを可視化する

http://www.brendangregg.com/FlameGraphs/memoryflamegraphs.html

1. bcc の stackcount で malloc などをトレースして stackcollapse.pl
  * これだと malloc の回数しか分からないが mallocstacks を使うと確保したサイズも考慮してくれる
  * 欠点としてはプログラムが4倍くらい遅くなる。それでも tcmalloc のトレース（6倍くらい遅くなる）よりは高速
2. perf record で syscalls:sys_enter_brk をサンプリングするか、bcc の stackcount で brk システムコールをトレースする
3. mmap をトレースする
4. page-fault をトレースする。実際にメモリに書き込まれたタイミングを知ることができる

## offcputime

https://github.com/iovisor/bcc/blob/master/INSTALL.md

```
sudo offcputime-bpfcc -u -f 10 > out.offcpustack
~/workspace/FlameGraph/flamegraph.pl --colors=io --countname=ns < out.offcpustack > offcpu.svg
```