### 手順

1. TeX Wikiを参考にして，[フォントをヒラギノ明朝に変更](http://oku.edu.mie-u.ac.jp/~okumura/texwiki/?Mac#i9febc9b)する。埋め込みも設定すること。残念ながらIPAmj明朝には未収録。(2015/05/11追記:Adobe-Japan1-6に対応している遊明朝，遊ゴシックでも可能な模様。Windows8.1以降 or OSX10.9以降なら使える。設定方法は[こちら](http://oku.edu.mie-u.ac.jp/~okumura/texwiki/?Mac#l68bf523))
2. [ISVDatabase](http://ivd.dicey.org/)を参考にして，CIDを手に入れる。今回はCID+14027だった。
3. 以下を参考にLaTeXを書く。

```latex
\documentclass[uplatex]{jsarticle}
\usepackage{otf}
\begin{document}
\CID{14027}
\end{document}
```

### 参考

* [IMEパッドでUnicodeの異体字セレクタを利用する](http://www.shuiren.org/chuden/teach/ms-ime2010/ime2010-8.htm)
* [IVSDatabase](http://ivd.dicey.org/)
* [Mac OS X 上のLaTeXで外字、異体字を使う方法](http://osksn2.hep.sci.osaka-u.ac.jp/~taku/osx/gaiji.html)