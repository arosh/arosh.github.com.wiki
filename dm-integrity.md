チェックサムの計算は integrity_sector_checksum で行っているっぽい

https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L1640

呼び出し元は integrity_metadata と __journal_read_write と do_journal_write と integrity_recalc なのでたぶん bitmap モードで呼ばれるのは integrity_metadata

https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L1772

ディスクへの書き込みは dm_integrity_rw_tag で行っているっぽい

https://elixir.bootlin.com/linux/v5.15.14/source/drivers/md/dm-integrity.c#L1405

metadata device を分割したコミット

https://github.com/torvalds/linux/commit/356d9d52e1221ba0c9f10b8b38652f78a5298329