最近、必要に迫られてJavaを書く機会があったので、その時に覚えたことの覚え書きです。殆どの機能はEclipseでも使えた気がします（最近Eclipse使っていないので記憶が曖昧）。

環境はMac版を想定しています。

ショートカット記号は以下のページを参照して下さい。

[Mac のキーボードショートカット - Apple サポート](https://support.apple.com/ja-jp/HT201236)

### 最初にやる設定

* Case sensitive completion
* Show line numbers = true
* Increase Font Size を2回やる

### 空気読め ⌥⏎

### 代入 ⌘⌥V

`new ArrayList<Integer>()` まで入力してからキーを押すと `ArrayList<Integer> list = new ArrayList<Integer>();` まで補間されます。

### Reformat Code ⌘⌥L

略

### Optimize Imports ⌘⌥O

略

### 引数忘れた ⌘P

https://www.jetbrains.com/idea/help/viewing-method-parameter-information.html

### なんでも検索 ⇧ → ⇧

### Quick Document ⌃J
### Quick Definition ⌘⇧I

http://samuraism.com/products/jetbrains/intellij-idea/quickstart/code-completion

### for文 `fori`

`for (int i = 0; i < N; i++)` のようなスニペットが補完されます。

### foreach文 `iter`

`for (type item : collection)` のようなスニペットが補完されます。

### ⌘J

スニペットがたくさん出てきます。

### ⌃N

コード生成メニューが出てきます。

### 参考になるサイト

* [IntelliJ IDEA クイックスタート | サムライズム](http://samuraism.com/products/jetbrains/intellij-idea/quickstart)
* [Eclipseのアレ、IntelliJ IDEAでどうやんの？ - 日々常々](http://irof.hateblo.jp/entry/20121223/p1)