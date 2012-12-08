```scala
/***
resolvers += "Twitter repo" at "http://maven.twttr.com/"

libraryDependencies += "com.twitter" % "util-eval" % "5.3.1"
*/

import com.twitter.util.Eval
import scala.testing.Benchmark
import scala.util.Random

val random = new Random

val report = new Benchmark {
  def run() = {
    val r = (new Eval).apply[Int => Int]("(x: Int) => x * x")
    println(r(random.nextInt(100)))
  }
}.runBenchmark(20)

println(report)
```