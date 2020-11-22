## SHOW ENGINE INNODB STATUS の読み方

https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html#innodb-buffer-pool-monitoring

## 手法

* new sublist から old sublist に移ったブロックの数、または old sublist から evict されたブロックの数をモニタリングする？
  * young に移動した数はわかるらしい