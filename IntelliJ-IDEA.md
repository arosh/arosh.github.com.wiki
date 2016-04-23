最近、必要に迫られてJavaを書く機会があったので、その時に覚えたことの覚え書きです。殆どの機能はEclipseでも使えた気がします（最近Eclipse使っていないので記憶が曖昧）。

環境はMac版を想定しています。

ショートカット記号は以下のページを参照して下さい。

[Mac のキーボードショートカット - Apple サポート](https://support.apple.com/ja-jp/HT201236)

### 最初にやる設定

* Case sensitive completion
* Show line numbers = true
* Increase Font Size を2回やる

### 空気読め Alt+Enter

ソースコード中に下線が出たら，とりあえず押してみる．

### なんでも検索 Shift → Shift

ショートカットを忘れたときには，思いつくキーワードで検索してみるとショートカットが表示される．

### カッコとかセミコロンを完成させて次の行へ Shift+Cmd+Enter

"Complete Current Statement"で検索

### 代入 Cmd+Alt+V

"variable"で検索

`new ArrayList<Integer>()` まで入力してからキーを押すと `ArrayList<Integer> list = new ArrayList<Integer>();` まで補間される。

### Reformat Code Cmd+Alt+L

"reformat"で検索

### Optimize Imports Cmd+Alt+O

"optimize"で検索 ("import"のmore...にもある)

### 引数忘れた Cmd+P

https://www.jetbrains.com/idea/help/viewing-method-parameter-information.html

### Quick Documentation Ctrl+J

"document"で検索

### Quick Definition Cmd+Shift+I

"definition"で検索

http://samuraism.com/products/jetbrains/intellij-idea/quickstart/quick-popups

### for文 `fori`

`for (int i = 0; i < N; i++)` のようなスニペットが補完されます。

### foreach文 `iter`

`for (type item : collection)` のようなスニペットが補完されます。

### Cmd+J

"template"で検索

スニペットがたくさん出てきます。

### Ctrl+N

コード生成メニューが出てきます。

### 構造マップ Cmd+F12

"file structure"で検索

http://samuraism.com/products/jetbrains/intellij-idea/quickstart/navigation

### 参考になるサイト

* [IntelliJ IDEA クイックスタート | サムライズム](http://samuraism.com/products/jetbrains/intellij-idea/quickstart)
* [Eclipseのアレ、IntelliJ IDEAでどうやんの？ - 日々常々](http://irof.hateblo.jp/entry/20121223/p1)