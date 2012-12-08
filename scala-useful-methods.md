## String#stripMargin(c: Char)

任意の指定した文字列（指定しなかった時は'|'）を先頭につけることで、前についたタブやスペースを無視してくれる。

Rubyでは、 <<-'EOS' とか書いたりしますね。

```scala
val s = """|＿人人 人人＿
           |＞ 突然の死 ＜
           |￣Y^Y^Y^Y^Y￣""".stripMargin
println(s)
```

## String#replaceAllLiterally

String#replaceAll(from, to) におけるfromの型はStringではなく「Stringで記述した正規表現」である。

つまり、"\*" や ".\*" などを渡すと、あんなことやこんなことができたりする。

replaceAllLiterally は、正規表現ではなく、文字列を取るので、"*"とか渡しても、そのまま置換してくれる。

例

```scala
"Hello, world.".replaceAll(".", "!")
//=> !!!!!!!!!!!!!

"Hello, world.".replaceAllLiterally(".", "!")
// => Hello, world!
```

## Object#copy

ケースクラス専用？

自分自身の持っている値を使って、新しいインスタンスを生成する。

可変の引数をとるので、名前付き引数を使えば、その値だけ変更することもできる


```scala
case class Book(title: String, price: Int, author: String)

val コップ本 = Book("Scalaスケーラブルプログラミング", 4830, "小田好先生")

def _2ndEdition(old: Book): Book = old.copy(title = old.title + "第2版")

println("""|＿人人人 人人人＿
           |＞ 突然の第2版 ＜
           |￣Y^Y^Y^Y^Y^Y^Y￣""".stripMargin)

println(_2ndEdition(コップ本))
```