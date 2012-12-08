```scala
import scala.util.{ Success, Failure }
import scala.concurrent.future
import scala.concurrent.ExecutionContext.Implicits.global
import java.util.concurrent.TimeUnit.MILLISECONDS.sleep

val g = (x: Int) => {
  sleep(x * 100)
  x
}

future { g(20) } onComplete {
  case Success(x) => println("Success: " + x)
  case Failure(e) => println("Failure: " + e)
}
```