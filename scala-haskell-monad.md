### Haskell
* fmap :: (a -> b) -> f a -> f b
* pure :: a -> f a
* <*> :: f (a -> b) -> f a -> f b
* join : f (f a) -> f a
* return :: a -> m a
* >>= (bind) :: m a -> (a -> m b) -> m b

```haskell
>>= :: m a -> (a -> m b) -> m b
(pure f) :: m (a -> m b)
(pure f) <*> (m a) :: m (m b)
join $ (pure f) <*> (m a) :: m b
(m a) >>= f = join $ (pure f) <*> m a
```

### Scala
* map (fa: F[A])(f: A => B): F[B]
* unit(コンストラクタ) (a: A): F[A]
* <*> (fa: F[A])(ff: F[A => B]): F[B]
* flatten (ffa: F[F[A]]): F[A]
* (return相当のものはコンストラクタ)
* flatMap (ma: M[A])(f: A => M[B]): M[B]

```scala
map(ma: M[A])(f: A => B): M[B]
flatMap(ma: M[A])(f: A => M[B]): M[B] = flatten( map( ma, a => map( unit(f), ff => ff(a) ) )
// = ma map { a => unit(f) map { ff => ff (a) } } flatten
// = unit(f) map { ma map _ } flatten
```