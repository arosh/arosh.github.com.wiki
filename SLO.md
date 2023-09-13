https://sre.google/workbook/alerting-on-slos/

## 1: Target Error Rate ≥ SLO Threshold

月間の SLO が 99.9% であるとき、たとえば10分間のエラーレートが 0.1% を超えたらアラートにする方法。

* good: アラートが一度も起きなければ確実に SLO 達成
* bad: 過敏すぎる。この例では 0.6 秒止まるだけで 0.1% を超える

## 2: Increased Alert Window

1 では10分間だったウィンドウをたとえば36時間に延ばす。

* good: 2分10秒止まるとアラートになる。これは妥当だろう
* good: アラートが一度も起きなければ確実に SLO 達成という性質は維持されている
* bad: アラートが一度 trigger されると auto resolve されるまで36時間かかってしまう

## 3: Incrementing Alert Duration

ウィンドウは10分に戻したとして（1と同じになった）、エラーレートが上がった状態が n 分継続したらアラートとする。

* good: 過敏すぎる状態は是正された
* bad: n が深刻度によって変わらない。全断した状態でもエラーレートが0.2%の状態でも、とにかくn分待たされる
* bad: たとえば n が10分だとすると、5分全断、5分エラーなし、という状態が繰り返されるパターンではアラートにならない。これは一度もアラートが起きていないのに SLO を大きく下回っていた、ということになりかねない

## 4: Alert on Burn Rate

| Burn rate | Error rate for a 99.99% SLO | Time to exhaustion |
| ----- | ----- | ----- |
| 1 | 0.01% | 28 days |
| 2 | 0.02% | 14 days |
| 10 | 0.1% | 2 days + 19.2 hours |
| 100 | 1% | 6 hours + 43.2 minutes |
| 500 | 5% | 80.6 minutes |
| 2500 | 25% | 16.1 minutes |
| 5000 | 50% | 8.1 minutes |
| 10000 | 100% | 4 minutes |
