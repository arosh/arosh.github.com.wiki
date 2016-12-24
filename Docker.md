## docker-machineのVMWare Fusionドライバ

`~` を含んでいると使えないという制約に引っかかっているらしく， `MACHINE_STORAGE_PATH` を適当な場所に変更する必要がある

https://github.com/docker/machine/issues/630#issuecomment-76235930

## Port Forward

VMWare Fusionの場合は `docker run -p ...` で指定してもlocalhostに生えるわけではないので…

`docker-machine ssh default -fN -L8080:localhost:8080`

## docker run一覧

* `docker run -d -e MYSQL_RANDOM_ROOT_PASSWORD=yes -v $(pwd)/mysql.conf.d:/etc/mysql/conf.d -p 3306:3306 mysql:5.7`
* `docker run -d --link mysql57:db -p 8080:80 phpmyadmin/phpmyadmin`