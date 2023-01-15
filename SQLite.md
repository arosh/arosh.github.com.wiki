## https://www.sqlite.org/atomiccommit.html

## https://www.sqlite.org/howtocorrupt.html

1, 2 はユーザーレベルで不適切な使い方をした時には損するという話（それはそう）。

3 は SYNC 操作がで実際にはディスクに永続化しない、嘘をついているようなデバイスを使った場合。SYNC 操作が write barrier 的な動作しかしないようなことがあり、durability が失われる（ただし consistency があるのが憎らしい）。

4 はハードレベルでの問題。Non-powersafe flash memory controllers では障害時に触っていないファイルが破損することがある。

5 はメモリ破損の問題。ECC を使いましょう。