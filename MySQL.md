### my.cnf

* https://github.com/kamipo/etcfiles/blob/master/etc/my.cnf
* https://cloud.google.com/sql/docs/mysql-flags

#### character_set_server

utf8mb4



#### innodb_flush_log_at_trx_commit

* https://github.com/arosh/arosh.github.com/wiki/ISUCON

### sql_mode

https://dev.mysql.com/doc/refman/5.7/en/sql-mode.html

5.7からのデフォルトは `ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION`

### 文字コード周り

* http://kujira16.hateblo.jp/entry/2016/09/20/013903
* http://stackoverflow.com/questions/24356090/difference-between-database-table-column-collation