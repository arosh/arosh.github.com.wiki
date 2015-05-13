### 過去に使ったパッケージ

#### textcomp

文中で± (`\textpm`) を表示するのに使った

#### booktabs

`tabular`の罫線をかっこ良くする。`\toprule`，`\midrule`，`\bottomrule`などが使える

#### graphicx

`\includegraphics`を使うため。よく使う。

#### latexsym

□とか△とかを入力するために導入したが，無くてもできるかもしれない。

[数学記号 [物理のかぎしっぽ]](http://hooktail.sub.jp/tex/symbol/mathsymbols.html)

#### url

URLをいい感じに表示する。

#### fancyvrb

`verbatim`を中央揃えにすることができる，`BVerbatim`というのが使える。

```latex
\begin{figure}
\centering
% \small
\begin{BVerbatim}
hoge~~~
\end{BVerbatim}
% \caption{}
% \label{}
\end{figure}

\begin{center}
\begin{BVerbatim}
hoge~~~
\end{BVerbatim}
\end{center}
```

### テクニック

#### \maketitleで日付が不要な場合

`\date{\empty}`

#### ページの余白の調整

`geometry`で設定するのが良いという情報を見かけたような記憶があるが，本当かどうか知らない。

```latex
\usepackage[top=20truemm,bottom=20truemm,left=20truemm,right=20truemm]{geometry}
```

#### 複数の数式を=で揃える

`eqnarray`を使うのが普通だと思っていたけど，そうでもないらしい。

[使ってはいけない LaTeX のコマンド・パッケージ・作法 - Ichiro Maruta Homepage](http://ichiro-maruta.blogspot.jp/2013/03/latex.html)