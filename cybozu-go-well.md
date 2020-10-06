https://github.com/cybozu-go/well

## Wait() とはなにか

1. `Environment` に対して `Stop()` または `Cancel()` が実行されるのを待つ
2. `Go()` で立ち上げられた goroutine が全部完了する（呼び出した関数が戻り値を返す）のを待つ
3. 念のため `Environment` が持っている context もキャンセルしておく。`Go()` で立ち上げられた関数が引数の `context.Context` をもとに新しく goroutine を立ち上げていた場合に zombie になってしまっているため、お行儀よく `cancel()` しておく。よく考えると `Go()` の中で関数呼び出しが終わったあとで `cancel()` しているのでこれは意味がないかもしれない。

`well.Wait()` はグローバルの `Environment` に対して `Wait()` しているだけ。

## Go() とはなにか

* `Wait()` や `Stop()` や `Cancel()` に対応した goroutine を立ち上げる
* 関数の戻り値の error に何か入っていたら Environment に `Cancel()` を送る
* 関数呼び出しが終わったあとでに、関数の渡した context を `cancel()` する
* もし Environment が既に `Stop()` や `Cancel()` されていたら goroutine の立ち上げはしない（graceful stop 対応）
