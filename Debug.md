競プロのデバッグに使えるツールを紹介する．

### ICPCで使える

#### -fsanitizer=address

GCC>=4.8でのみ使える．Ubuntuなら14.04以降．

#### GDB

### ICPCで使えない

#### Valgrind

アクセス違反・メモリリークの検知，キャッシュプロファイラ，ヒーププロファイラ，コールグラフなどの機能が含まれたフレームワーク．

デフォルトで実行されるのは`--tool=memcheck`である．`--leak-check`はメモリリークの情報の表示方法に関するオプションで，`--leak-check=full`に設定しているサイトが多いが，競プロ的にはメモリリークにはあまり関心が無いので設定しなくて良いと思う (デフォルトは`--leak-check=summary`で，個別のメモリリークの詳細を表示しない)

競プロ的にはアクセス違反が一番気になるところだが，valgrindよりも`-fsanitizer=address`のほうが厳密にチェックしてくれている気がする．

https://access.redhat.com/documentation/ja-JP/Red_Hat_Enterprise_Linux/6/html/Performance_Tuning_Guide/s-memory-valgrind.html

`--tool=massif`にも興味があるので，誰か調べてほしい

https://access.redhat.com/documentation/ja-JP/Red_Hat_Enterprise_Linux/6/html/Performance_Tuning_Guide/ch05s03s03.html

`--tool=callgrind`もおもしろそう

callgrindの使い方

```
$ g++ -O2 -g hello.cpp # -fno-omit-frame-pointerを付けたほうが良い場合もあるのかもしれない
$ valgrind --tool=callgrind ./a.out
$ kcachegrind callgrind.out.$pid # GUIを入れるのが環境によってはめんどい
$ callgrind_annotate --auto=yes callgrind.out.$pid # CUIでも見られるが，kcachegrindほどは見やすくない
```

massifの使い方

```
$ g++ -O2 -g hello.cpp # -fno-omit-frame-pointerを付けたほうが良い場合もあるのかもしれない
$ valgrind --tool=massif ./a.out
$ ms_print massif.out.$pid
```

#### Clang

便利なsanitizerがたくさんある．

http://clang.llvm.org/docs/UsersManual.html

#### google-perftools

### 参考

* https://www.ipa.go.jp/security/awareness/vendor/programmingv2/contents/c904.html