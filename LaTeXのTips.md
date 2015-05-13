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

#### \maketitleで日付は不要

`\date{\empty}`