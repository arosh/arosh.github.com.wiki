https://github.com/go-sql-driver/mysql/blob/master/README.md

## allowAllFiles

`LOAD DATA LOCAL INFILE` を使うときは事前にディレクトリを明示的に許可しておかないといけなくなるという変更が MySQL に最近入った。このオプションで true を設定すると全部許可されるが、非推奨である。

## allowCleartextPasswords

ハッシュ化や暗号化なしでパスワードをやり取りする cleartext という認証プラグインがあるが、それの利用を許可する。デフォルトではオフ。
