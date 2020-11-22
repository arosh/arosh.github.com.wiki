## SHOW ENGINE INNODB STATUS の読み方

https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html#innodb-buffer-pool-monitoring

## 手法

* new sublist から old sublist に移ったブロックの数、または old sublist から evict されたブロックの数をモニタリングする？
  * young に移動した数はわかるらしい
* Oracle には Buffer Pool Advisory という便利な機能がある
  http://ichannel.tokyo/technoracle/awr%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%82%92%E8%AA%AD%E3%81%BF%E8%A7%A3%E3%81%8F%EF%BC%95%E3%80%80%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%83%97%E3%83%BC%E3%83%AB%E7%B5%B1%E8%A8%88/3310/#Buffer_Pool_Advisory