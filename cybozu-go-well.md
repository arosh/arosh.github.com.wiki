https://github.com/cybozu-go/well

## Wait() とはなにか

1. `Environment` に対して `Stop()` または `Cancel()` が実行されるのを待つ
2. `Go()` で立ち上げられた goroutine が全部完了する（呼び出した関数が戻り値を返す）のを待つ
3. 念のため `Environment` が持っている context もキャンセルしておく。`Go()` で立ち上げられた関数が引数の `context.Context` をもとに新しく goroutine を立ち上げていた場合に zombie になってしまっているため、お行儀よく `cancel()` しておく

`well.Wait()` はグローバルの `Environment` に対して `Wait()` しているだけ。