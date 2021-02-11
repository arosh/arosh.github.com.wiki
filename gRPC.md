## ステータスコード

* https://qiita.com/Hiraku/items/0549e4cf7079d22b27e8
* https://grpc.io/docs/guides/error/

## 雑多な Tips

* protobuf ではすべての値が optional だが、厳密にいうとゼロ値と None を区別できない問題がある。こういうときは StringValue や Int32Value を使う
  https://qiita.com/yatarou/items/5f49b91ebb5229e2f0c1