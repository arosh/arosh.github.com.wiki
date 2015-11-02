http://qa.atmarkit.co.jp/q/2923

## MySQLの設定

https://yakst.com/en/posts/200

5.6

### innodb_flush_log_at_trx_commit

* 0: 最も高速．MySQLのクラッシュによってデータが消失する可能性がある．
* 1: デフォルト．最も低速．最もデータが安全．
* 2: 中間の速度．OSのクラッシュや停電によってデータが消失する可能性がある．

http://tech.g.hatena.ne.jp/rx7/20110211/p1

1が最も安全だが，そもそもデータの書き込み中にOSのクラッシュや停電が起こるとデータが消失する可能性があるので，2と大差ないかもしれない．1と2は3倍程度の差がある．ISUCONなら0で良さそう．