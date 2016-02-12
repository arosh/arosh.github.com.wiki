### `figsize`

`plt.figure(figsize=(width_inch,height_inch))`によってインチ単位で設定ができる．この設定によって文字サイズや余白の大きさのバランスが決まるので，最初にインチ単位で設定する．解像度は`plt.savefig`の`dpi`オプションで決める．

A4用紙に2段組の資料の場合は`figsize=(4,3)`，A4用紙に1段組の資料の場合は`figsize=(8,6)`がちょうど良いように感じられる．

### 箱ひげ図

MatplotlibやRが出力するデフォルトの箱ひげ図は，日本の教科書で習うものとルールがかなり異なる．以下のページに一度目を通すことを勧める．

http://stackoverflow.com/questions/17725927/boxplots-in-matplotlib-markers-and-outliers

日本の教科書で習うものに準拠する場合は`plt.boxplot(data, showmeans=True, whis='range')`などの設定が必要．

### `plt.gca()`

あんまりお行儀が良いとは思えないのだが，`plt.gca()`で現在のaxisが取れる．