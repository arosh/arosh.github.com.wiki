```scala
def fizzbuzz(n: Int): String = {
  if (n % 15 == 0) "FizzBuzz"
  else if (n % 3 == 0) "Fizz"
  else if (n % 5 == 0) "Buzz"
  else n.toString()
}

def fizzbuzz(n: Int) = ((n % 3 === 0 option "Fizz") |+| (n % 5 === 0 option "Buzz")) | n.shows

val fizzbuzz: Int => String = { n => ((n % 3 === 0 option "Fizz") |+| (n % 5 === 0 option "Buzz")) | n.shows }

val io: IO[Unit] = (1 to 100).map(fizzbuzz >>> putStrLn).sumr
```