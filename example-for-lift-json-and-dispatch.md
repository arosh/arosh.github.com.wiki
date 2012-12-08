### 今ならjson4sを使ったほうがいいです

参考: [lift-jsonの代わりにjson4sを使うべき？ - scalaとか・・・](http://d.hatena.ne.jp/xuwei/20121101/1351721889)

```scala
import net.liftweb.json._
import dispatch._
import scala.xml.XML

case class Super(problem_list: ProblemList)

case class ProblemList(problem: List[Problem])

case class Problem(
  id: String, name: String,
  problemtimelimit: String,
  problemmemorylimit: String)

object Main extends App {

  val aoj_url = url("http://judge.u-aizu.ac.jp/onlinejudge/webservice/problem_list")
  val query = Map[String, String](
    "volume" -> 24.toString
  )

  val json = Http(aoj_url <<? query >- { x =>
    val replaced = x.replaceAllLiterally("\n", "")
    val xml = XML.loadString(replaced)
    Xml.toJson(xml)
  })

  //println(pretty(render(json)))

  implicit val formats = DefaultFormats

  println(json.extract[Super])
}
```