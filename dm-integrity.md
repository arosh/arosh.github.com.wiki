チェックサムの計算は integrity_sector_checksum で行っているっぽい

https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L1640

呼び出し元は integrity_metadata と __journal_read_write と do_journal_write と integrity_recalc なのでたぶん bitmap モードで呼ばれるのは integrity_metadata

https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L1772

ディスクへの書き込みは dm_integrity_rw_tag で行っているっぽい

https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L1405

metadata device を分割したコミット

https://github.com/torvalds/linux/commit/356d9d52e1221ba0c9f10b8b38652f78a5298329

log2_buffer_sectors は dm_bufio_client_create の引数となるバッファサイズ。`1 << SECTOR_SIZE << log2_buffer_sectors` がよく計算される。

* https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L4129
* https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L4420

block_size は block（チェックサムひとつに対応するディスク領域のサイズ）のサイズで 512 ～ 4096。sectors_per_bit は何セクタがビットマップの1ビットに対応するか。`512*sectors_per_bit >= block_size`

https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L4328

block_size を 4096 としたとき、40TB のボリュームに対するチェックサムの数は 10^10 程度になる。もしチェックサムが4バイト (2^32) しかなかったら1回のバックアップで数個くらいは意図せずチェックサムが重複してしまう。よってチェックサムは8バイトくらいは欲しい。このときチェックサムの総容量は 80GB。crc64 は無いので md5 か sha1 か sha256 か

https://elixir.bootlin.com/linux/v5.15.14/source/crypto/hash_info.c#L11