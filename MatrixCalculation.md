## Eigen

C++が使える環境で、ガチガチにチューニングするほどでも無いなら、Eigenというライブラリを使うのが、最もお手軽。

## その他のライブラリ

[C++で使える線形代数ライブラリ - Ideals and Reality](http://d.hatena.ne.jp/alwei/20101120/1290248662)

## BLAS関係のまとめ

BLASという行列演算のコアライブラリの規格がある。

その実装としては、ATLAS(BSDライセンス)、GotoBLAS(商用利用、再配布には許可が必要)、Intel MKL(Linux版でかつ非商用利用の場合に限り、無償で利用できる)などがある。

実際に利用する際には、CLAPACKなどのラッパーを介することが普通。

[Linux で CLAPACK バージョン 3.2.1 のビルドとインストール](http://www.kkaneko.com/rinkou/linux/clapacklinux.html)