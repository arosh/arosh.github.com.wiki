`httpd:2.4.38` の `httpd.conf` には以下のように利用できるモジュールが列挙されている。それぞれのモジュールの目的を簡単に調べた。

```
LoadModule mpm_event_module modules/mod_mpm_event.so
#LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
#LoadModule mpm_worker_module modules/mod_mpm_worker.so
LoadModule authn_file_module modules/mod_authn_file.so
#LoadModule authn_dbm_module modules/mod_authn_dbm.so
#LoadModule authn_anon_module modules/mod_authn_anon.so
#LoadModule authn_dbd_module modules/mod_authn_dbd.so
#LoadModule authn_socache_module modules/mod_authn_socache.so
LoadModule authn_core_module modules/mod_authn_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule authz_groupfile_module modules/mod_authz_groupfile.so
LoadModule authz_user_module modules/mod_authz_user.so
#LoadModule authz_dbm_module modules/mod_authz_dbm.so
#LoadModule authz_owner_module modules/mod_authz_owner.so
#LoadModule authz_dbd_module modules/mod_authz_dbd.so
LoadModule authz_core_module modules/mod_authz_core.so
#LoadModule authnz_ldap_module modules/mod_authnz_ldap.so
#LoadModule authnz_fcgi_module modules/mod_authnz_fcgi.so
LoadModule access_compat_module modules/mod_access_compat.so
LoadModule auth_basic_module modules/mod_auth_basic.so
#LoadModule auth_form_module modules/mod_auth_form.so
#LoadModule auth_digest_module modules/mod_auth_digest.so
#LoadModule allowmethods_module modules/mod_allowmethods.so
#LoadModule isapi_module modules/mod_isapi.so
#LoadModule file_cache_module modules/mod_file_cache.so
#LoadModule cache_module modules/mod_cache.so
#LoadModule cache_disk_module modules/mod_cache_disk.so
#LoadModule cache_socache_module modules/mod_cache_socache.so
#LoadModule socache_shmcb_module modules/mod_socache_shmcb.so
#LoadModule socache_dbm_module modules/mod_socache_dbm.so
#LoadModule socache_memcache_module modules/mod_socache_memcache.so
#LoadModule watchdog_module modules/mod_watchdog.so
#LoadModule macro_module modules/mod_macro.so
#LoadModule dbd_module modules/mod_dbd.so
#LoadModule bucketeer_module modules/mod_bucketeer.so
#LoadModule dumpio_module modules/mod_dumpio.so
#LoadModule echo_module modules/mod_echo.so
#LoadModule example_hooks_module modules/mod_example_hooks.so
#LoadModule case_filter_module modules/mod_case_filter.so
#LoadModule case_filter_in_module modules/mod_case_filter_in.so
#LoadModule example_ipc_module modules/mod_example_ipc.so
#LoadModule buffer_module modules/mod_buffer.so
#LoadModule data_module modules/mod_data.so
#LoadModule ratelimit_module modules/mod_ratelimit.so
LoadModule reqtimeout_module modules/mod_reqtimeout.so
#LoadModule ext_filter_module modules/mod_ext_filter.so
#LoadModule request_module modules/mod_request.so
#LoadModule include_module modules/mod_include.so
LoadModule filter_module modules/mod_filter.so
#LoadModule reflector_module modules/mod_reflector.so
#LoadModule substitute_module modules/mod_substitute.so
#LoadModule sed_module modules/mod_sed.so
#LoadModule charset_lite_module modules/mod_charset_lite.so
#LoadModule deflate_module modules/mod_deflate.so
#LoadModule xml2enc_module modules/mod_xml2enc.so
#LoadModule proxy_html_module modules/mod_proxy_html.so
LoadModule mime_module modules/mod_mime.so
#LoadModule ldap_module modules/mod_ldap.so
LoadModule log_config_module modules/mod_log_config.so
#LoadModule log_debug_module modules/mod_log_debug.so
#LoadModule log_forensic_module modules/mod_log_forensic.so
#LoadModule logio_module modules/mod_logio.so
#LoadModule lua_module modules/mod_lua.so
LoadModule env_module modules/mod_env.so
#LoadModule mime_magic_module modules/mod_mime_magic.so
#LoadModule cern_meta_module modules/mod_cern_meta.so
#LoadModule expires_module modules/mod_expires.so
LoadModule headers_module modules/mod_headers.so
#LoadModule ident_module modules/mod_ident.so
#LoadModule usertrack_module modules/mod_usertrack.so
#LoadModule unique_id_module modules/mod_unique_id.so
LoadModule setenvif_module modules/mod_setenvif.so
LoadModule version_module modules/mod_version.so
#LoadModule remoteip_module modules/mod_remoteip.so
#LoadModule proxy_module modules/mod_proxy.so
#LoadModule proxy_connect_module modules/mod_proxy_connect.so
#LoadModule proxy_ftp_module modules/mod_proxy_ftp.so
#LoadModule proxy_http_module modules/mod_proxy_http.so
#LoadModule proxy_fcgi_module modules/mod_proxy_fcgi.so
#LoadModule proxy_scgi_module modules/mod_proxy_scgi.so
#LoadModule proxy_uwsgi_module modules/mod_proxy_uwsgi.so
#LoadModule proxy_fdpass_module modules/mod_proxy_fdpass.so
#LoadModule proxy_wstunnel_module modules/mod_proxy_wstunnel.so
#LoadModule proxy_ajp_module modules/mod_proxy_ajp.so
#LoadModule proxy_balancer_module modules/mod_proxy_balancer.so
#LoadModule proxy_express_module modules/mod_proxy_express.so
#LoadModule proxy_hcheck_module modules/mod_proxy_hcheck.so
#LoadModule session_module modules/mod_session.so
#LoadModule session_cookie_module modules/mod_session_cookie.so
#LoadModule session_crypto_module modules/mod_session_crypto.so
#LoadModule session_dbd_module modules/mod_session_dbd.so
#LoadModule slotmem_shm_module modules/mod_slotmem_shm.so
#LoadModule slotmem_plain_module modules/mod_slotmem_plain.so
#LoadModule ssl_module modules/mod_ssl.so
#LoadModule optional_hook_export_module modules/mod_optional_hook_export.so
#LoadModule optional_hook_import_module modules/mod_optional_hook_import.so
#LoadModule optional_fn_import_module modules/mod_optional_fn_import.so
#LoadModule optional_fn_export_module modules/mod_optional_fn_export.so
#LoadModule dialup_module modules/mod_dialup.so
#LoadModule http2_module modules/mod_http2.so
#LoadModule proxy_http2_module modules/mod_proxy_http2.so
#LoadModule lbmethod_byrequests_module modules/mod_lbmethod_byrequests.so
#LoadModule lbmethod_bytraffic_module modules/mod_lbmethod_bytraffic.so
#LoadModule lbmethod_bybusyness_module modules/mod_lbmethod_bybusyness.so
#LoadModule lbmethod_heartbeat_module modules/mod_lbmethod_heartbeat.so
LoadModule unixd_module modules/mod_unixd.so
#LoadModule heartbeat_module modules/mod_heartbeat.so
#LoadModule heartmonitor_module modules/mod_heartmonitor.so
#LoadModule dav_module modules/mod_dav.so
LoadModule status_module modules/mod_status.so
LoadModule autoindex_module modules/mod_autoindex.so
#LoadModule asis_module modules/mod_asis.so
#LoadModule info_module modules/mod_info.so
#LoadModule suexec_module modules/mod_suexec.so
<IfModule !mpm_prefork_module>
        LoadModule cgid_module modules/mod_cgid.so
</IfModule>
<IfModule mpm_prefork_module>
        LoadModule cgi_module modules/mod_cgi.so
</IfModule>
#LoadModule dav_fs_module modules/mod_dav_fs.so
#LoadModule dav_lock_module modules/mod_dav_lock.so
#LoadModule vhost_alias_module modules/mod_vhost_alias.so
#LoadModule negotiation_module modules/mod_negotiation.so
LoadModule dir_module modules/mod_dir.so
#LoadModule imagemap_module modules/mod_imagemap.so
#LoadModule actions_module modules/mod_actions.so
#LoadModule speling_module modules/mod_speling.so
#LoadModule userdir_module modules/mod_userdir.so
LoadModule alias_module modules/mod_alias.so
#LoadModule rewrite_module modules/mod_rewrite.so
```

### mpm_event_module, mpm_prefork_module, mpm_worker_module

Multi-Processing Module (MPM) として何を使うか。Apache 2.4 からは event がデフォルト。

### mod_authn_file, mod_authn_dbm, mod_authn_anon, mod_authn_dbd, mod_authn_socache

Basic 認証や Digest 認証でユーザー情報を扱う機会があるが、ユーザー情報を保存するデータストアは認証のモジュールからは切り出されてプラガブルになっている。

よく使われるものは mod_authn_file で、これは AuthUserFile ディレクティブ、つまり `.htpasswd` を使うのに必要。

おもしろいのは mod_authn_dbd で、これを使うといろいろな [SQL データベース](https://httpd.apache.org/docs/2.4/mod/mod_dbd.html#dbdriver) にユーザー情報を格納できる。しかし静的コンテンツへのアクセスごとにデータベースへの問い合わせが発生するのは遅いので mod_authn_socache によって認証情報をキャッシュすることができる。

### mod_authn_core

認証のためのコアモジュールで、たとえば認証の設定に必要不可欠な AuthType ディレクティブはこのモジュールによって提供されている。

### mod_authz_host, mod_authz_groupfile, mod_authz_user, mod_authz_dbm, mod_authz_owner, mod_authz_dbd

こちらは認可のためのモジュール。

* mod_authz_host … 接続元のホストの IP やドメイン名によって認可が行えるモジュール。`Require local` と書くとローカルホストからの接続のみ許可することができる
* mod_authz_groupfile … `mygroup: bob joe anne` のような書式で書かれたテキストファイルを AuthGroupFile で与えることで特定のグループに含まれるユーザーにアクセスを認可することができる
* mod_authz_user … `Require user` によって特定のユーザーにアクセスを許可することができる
* mod_authz_dbm … GDBM などに認可情報を格納できる
* mod_authz_owner … アクセスしようとしているファイルのオーナー情報とアクセスしようしているユーザー名の比較によってアクセスを許可することができる
* mod_authz_dbd … [SQL データベース](https://httpd.apache.org/docs/2.4/mod/mod_dbd.html#dbdriver) に認可情報を格納できる

### mod_authz_core

認可のためのコアモジュールで、たとえば認可の設定に必要不可欠な Require はこのモジュールによって提供されている。

### mod_authnz_ldap, mod_authnz_fcgi

認証認可で共用のモジュールもある。それぞれ LDAP と FastCGI バックエンドに認証認可を委譲する。

### mod_access_compat

古き良き Order, Allow, Deny ディレクティブを使うのに必要。mod_authz_core が提供する Require への移行が推奨されている。

### mod_auth_basic

HTTP Basic 認証の実装を含むモジュール。認証の実装は mod_authn_* に移譲されている。

### mod_auth_form

Basic 認証ではなく HTTP POST と Cookie セッションによって認証が行えるモジュール。典型的には `httpd_username` と `httpd_password` というパラメータで認証情報を送信する `<form>` を作ることで実装できる。

### mod_auth_digest

HTTP Digest 認証の実装を含むモジュール。

### mod_allowmethods

利用可能な HTTP メソッドを制限する AllowMethods ディレクティブが使用可能になる。

### mod_isapi

IIS の拡張に使われる Internet Server extension API を利用するためのモジュール。もちろん Windows 用。

### mod_file_cache

Apache の起動時に指定したファイルをメモリにキャッシュして絶対にオンメモリで処理したいときに使うモジュール。ファイルを変更させた場合には Apache を再起動しなければならないなど不便な点も多い。

### mod_cache, mod_cache_disk, mod_cache_socache

RFC 2616、すなわち Cache-Control により動的コンテンツを Apache でキャッシュするモジュール。キャッシュした内容を保存するストレージバックエンドは切り出されている

* mod_cache_disk … ディスクに書き出す
* mod_cache_socache … Redis や memcached といった [shared object cache](https://httpd.apache.org/docs/2.4/socache.html) にキャッシュを保存するためのモジュール。実際に利用される shared object cache の実装のモジュールも追加でロードする必要がある

### mod_socache_shmcb, mod_socache_dbm, mod_socache_memcache

shared object cache のそれぞれのバックエンドに対応するモジュール。

### mod_watchdog

定期的にタスクを実行する機能を他のモジュールに提供するモジュール。mod_heartbeat, mod_heartmonitor, mod_md, mod_proxy_hcheck が利用するらしい。

### mod_macro

`<Macro>` セクションによってテンプレートを作り `Use` ディレクティブによって実体化可能なマクロを利用するためのモジュール。

### mod_dbd

mod_authz_dbd のように SQL データベースをストレージバックエンドとして利用するモジュールにストレージバックエンドの実体を提供するモジュール。

### mod_bucketeer

ドキュメントなし。

### mod_dumpio

デバッグ用にすべての生のリクエストとレスポンスをログに出力するモジュール。

### mod_echo

プロトコルモジュールの実装例として提供されているエコーサーバー。

### mod_example_hooks

SetHandler によってコールバックとして設定されるモジュールの実装例。

### mod_case_filter, mod_case_filter_in, mod_example_ipc

ドキュメントなし。

### mod_buffer

高コストなバックエンドに接続しているとき、低速なクライアントへのレスポンスの遅延がバックエンドのリソース占有時間を増大させることがある。このような場合はレスポンスを Apache でバッファリングしてバックエンドのリソースを解放することが有効である。mod_buffer はそのためのバッファリングの仕組みを提供するモジュールである。

### mod_data

リソースをリクエストしたときにリソースではなくリソースの RFC2397 data URL 形式のテキストが得られるようになるモジュール。具体的なユースケースは不明。

### mod_ratelimit

`SetOutputFilter RATE_LIMIT` を指定することによりレートリミットを設定することができるモジュール。

### mod_reqtimeout

`RequestReadTimeout` ディレクティブによりタイムアウトを設定できるようになるモジュール。

### mod_ext_filter

外部コマンドをフィルターとしてレスポンスを変換してからクライアントに返すことができるモジュール。レスポンスごとにプロセス呼び出しが発生するため遅いが、シンプルに実装できる。

### mod_request

静的ファイルのデフォルトのハンドラーなど、リクエストボディを捨てる動きをするハンドラーはいくつかあるが、モジュール側でリクエストボディを使いたいのに使えなくて困ることがある。`KeptBodySize` を設定すると、指定した容量までリクエストボディが Apache 側で保持されるようになる。

### mod_include

Server Side Include (SSI) を利用するためのモジュール。

### mod_filter

レスポンスにフィルターをかけるのに使われるモジュール。典型的には gzip 圧縮のために使われる。

### mod_reflector

リクエストボディをそのままレスポンスボディとして返すモジュール。典型的にはファイルを POST すると圧縮して返したり、画像を POST するとリサイズして返すような仕組みの開発に使われる。

### mod_substitute

レスポンスを強引に置換する機能を提供するモジュール。典型的にはバックエンドから返されたページに含まれるリンクのホスト部が内部用のホスト名になってしまっている場合に強引に書き換えるのに使われる。

### mod_sed

mod_substitute は置換のみだったが、こちらはもっと複雑なテキスト編集ができる。

### mod_charset_lite

レスポンスのエンコーディングを変換するモジュール。

### mod_deflate

DEFLATE フィルタによりレスポンスの圧縮機能を提供するモジュール。

### mod_xml2enc

libxml2 が読み込めるようにエンコーディングを UTF-8 に変換するモジュール。mod_proxy_html と組み合わせて利用することが想定されている。

### mod_proxy_html

Apache をリバースプロキシとして利用している環境においてバックエンドから返された HTML を書き換えるのに使われるモジュール。

### mod_mime

Content-Encoding などのヘッダをレスポンスに付与したり、AddType によって拡張子と MIME タイプの関連付けを設定したりする機能を提供するモジュール。`AddHandler` で拡張子に対してハンドラーを設定する機能もこのモジュールが提供している。

### mod_ldap

Apache が利用する LDAP にコネクションプールやキャッシュの機能を追加して強化するモジュール。

### mod_log_config

ログ収集のために `LogFormat` などのディレクティブを提供するモジュール。

### mod_log_debug

デバッグ用に error.log にメッセージを出力するためのモジュール。

### mod_log_forensic

フォレンジックログと呼ばれる HTTP リクエストの詳細なログを出力するのに使われるモジュール。

### mod_logio

送受信したリクエストとレスポンスのサイズをログに記録する機能を提供するモジュール。

### mod_lua

`SetHandler lua-script` により Lua にリクエストの処理を委譲するモジュール。

### mod_env

SetEnv などのディレクティブにより CGI に渡す環境変数を設定できる。

### mod_mime_magic

file コマンドと同様の方法によって、すなわちファイルの先頭の数バイトから参照することによって MIME タイプを判別するモジュール。もちろん mod_mine によって明示的に MIME タイプを与えたり拡張子から判別するほうが処理が軽いので、このモジュールは mod_mine で判別できなかった場合の「二次防衛線」として利用されることを期待している。

### mod_cern_meta

CERN HTTPD Meta file semantics というものがあり、それのエミュレーションのためのモジュール。

### mod_expires

Cache-Control と Expires ヘッダをレスポンスに設定するための `ExpiresDefault` ディレクティブなどを提供するモジュール。

### mod_headers

任意のレスポンスヘッダを設定する `Header` ディレクティブと、任意のリクエストヘッダをリクエスト処理前に注入する `RequestHeader` ディレクティブを提供するモジュール。

### mod_ident

RFC 1413 で定義された Ident 認証と呼ばれる TCP ベースのユーザートラッキングの仕組みにより接続元ユーザーをトラッキングするモジュール。この方式はクライアントの正直さに依存する方法なので信頼性は低い。

### mod_usertrack

Cookie ベースのユーザートラッキングを提供するモジュール。ログに出力ことはできるがリクエストヘッダを付与してバックエンドに渡す機能はなさそう。

### mod_unique_id

環境変数 `UNIQUE_ID` にリクエスト固有の一意のトークンを付与するモジュール。現代では UUID v1 が付与されたほうが嬉しい場合が多そう。

### mod_setenvif

リクエストの情報（たとえば User-Agent や Remote_Host）がパターンにマッチするかどうかによって環境変数に値を設定する SetEnvIf などのディレクティブを提供するモジュール。

### mod_version

`IfVersion` セクションによりバージョン依存の設定を入れる。

### mod_remoteip

L7LB 配下に Apache がいるとき接続元 IP アドレスが L7LB になってしまう問題の対処として `RemoteIPHeader` ディレクティブにより指定された `X-Forwarded-For` などのリクエストヘッダを接続元 IP アドレスと解釈して上書きする機能を提供するモジュール。

### mod_proxy

フォワードプロキシ、またはリバースプロキシの機能を提供するモジュール。関連するモジュールが多数ある。

以下はプロキシしたいプロトコルによって必要となるモジュールである。

* mod_proxy_connect … SSL をトンネリングする場合に必要となる CONNECT メソッドをサポート
* mod_proxy_ftp
* mod_proxy_http
* mod_proxy_fcgi
* mod_proxy_scgi
* mod_proxy_uwsgi
* mod_proxy_fdpass … AF_UNIX domain socket へのプロキシをサポート
* mod_proxy_wstunnel … WebSocket のトンネリングをサポート
* mod_proxy_ajp … Apache JServ Protocol をサポート

以下はそのほかの機能を提供するモジュールである。

* mod_proxy_balancer … リバースプロキシをロードバランサーとして利用するためのコア機能を提供するモジュール。ロードバランシングのアルゴリズムの実装は別で提供されている
* mod_proxy_express … DBM ファイルに ServerName とバックエンドの URL を書き込むことにより動的にリバースプロキシを構成するためのモジュール
* mod_proxy_hcheck … ヘルスチェックの機能を実装したモジュール

### mod_session

Apache だけでセッションを実現するモジュール。`SessionHeader` ディレクティブで指定したリクエストヘッダを設定することでセッションに書き込み、`SessionEnv On` を設定して `HTTP_SESSION` 環境変数を読みだすことでセッションを読み出すことができる。

`mod_session_cookie` を使えばセッションのデータの保存先が Cookie に、`mod_session_dbd` を使えば `mod_dbd` に対応しているデータベースが保存先になる。

`mod_session_crypto` を使えばセッションのデータをシークレットで暗号化できる。`SessionHeader` や `HTTP_SESSION` で読み書きされるデータは平文のまま扱える。

### mod_slotmem_shm, mod_slotmem_plain

ドキュメントなし。モジュールの開発者向け？

### mod_ssl

SSL を有効化するためのモジュール。

### mod_optional_hook_export, mod_optional_hook_import, mod_optional_fn_import, mod_optional_fn_export

ドキュメントなし。

### mod_dialup

ダイヤルアップモデムに適した帯域制限を設定することができるモジュール。

### mod_http2

Apache で HTTP/2 を利用するためのモジュール。HTTP/2 対応については以下のチュートリアルがある。

https://httpd.apache.org/docs/2.4/howto/http2.html

### mod_proxy_http2

mod_proxy を HTTP/2 に対応させるモジュール。HTTP/2 over TCP (h2c) も使える。

### mod_lbmethod_byrequests, mod_lbmethod_bytraffic, mod_lbmethod_bybusyness, mod_lbmethod_heartbeat

mod_proxy_balancer で利用されるロードバランシングのアルゴリズムの実装を提供するモジュール。

### mod_unixd

指定された `User` や `Group` に降格したり `ChrootDir` で指定したディレクトリに chroot するなどの簡易的なセキュリティ対策を実現するためのモジュール。

### mod_heartbeat, mod_heartmonitor

mod_heartbeat が広報したハートビートを mod_heartmonitor で受け取って mod_lbmethod_heartbeat で利用するといった機能を提供するモジュール。

### mod_dav

WebDAV を利用するためのモジュール。

### mod_status

`SetHandler server-status` を設定することで Apache の状態を、たとえば処理中のリクエスト数などを出力するエンドポイントを作成できる。

### mod_autoindex

[公開リポジトリ](http://ftp.jaist.ac.jp/pub/) でよく見かけるようなディレクトリインデックスを表示するためのモジュール。

### mod_asis

ファイルの内容をそのまま HTTP のレスポンスとして返す `send-as-is` ハンドラーを提供する。たとえばファイルの先頭に

```text
Status: 301 Moved Permanently
Location: http://example.com/
```

のように書いたファイルを設置すれば 301 が返せるようになる。

### mod_info

`SetHandler server-info` を設定することで Apache の情報、たとえばバージョンや利用可能なモジュールを出力するエンドポイントを作成できる。

### mod_suexec

`SuexecUserGroup` ディレクティブにより CGI を実行するときのユーザーとグループを設定できる。

### mod_cgi, mod_cgid

`cgi-script` ハンドラーを設定することで CGI を実行することができるようになるモジュール。mpm_prefork_module 以外を使っているときは mod_cgid を使う必要がある。

### mod_dav_fs

mod_dav モジュールのバックエンドとして Apache が動いているファイルシステムを利用するためのモジュール。基本的な使い方なので、単に `Dav On` と指定するだけで `Dav filesystem` と指定したのと同じことになる。

### mod_dav_lock

mod_dev モジュールのバックエンドから利用するためのロックの API を提供するモジュール。

### mod_vhost_alias

バーチャルホストに応じて `DocumentRoot` と `ScriptAlias` を動的に決定することができるモジュール。それ以外の設定で動的に変更できるのは `.htaccess` を使って変更できるディレクティブに限られるのが惜しい。

### mod_negotiation

HTTP content negotiation、すなわち `Accept-Language` などのリクエストヘッダに応じて適切なレスポンスを返すことができる仕組みを利用するためのモジュール。

### mod_dir

URL にディレクトリ名が指定されたときの挙動をサポートするモジュール。`DirectoryIndex` ディレクティブの指定により `index.html` を返したりする機能を含む。

### mod_imagemap

インフラエンジニアの中で利用経験がある人は少ないのではないかと思うが、HTML image map という仕様により画像中の指定された部分にリンクや代替テキストを付与することができる。例としては以下のページを参照。

https://www.w3schools.com/html/html_images_imagemap.asp

このために必要な map ファイルの生成をサポートするモジュール。

### mod_actions

特定の条件のリクエストがあったとき、指定した CGI を呼び出すモジュール。`Action` ディレクティブでは指定した MIME タイプがリクエストされたときに CGI を呼び出す。`Script` ディレクティブでは指定した HTTP メソッドがリクエストされたときに CGI を呼び出す。

### mod_speling

リクエストされたドキュメントは見つからないが、それによく似た名前のドキュメントが見つかった場合に代わりにレスポンスを返す機能を提供するモジュール。大文字小文字の区別と、一文字までの綴りの間違いに対応する。

### mod_userdir

しばしば見かける `http://example.com/~user/` のリクエストによりユーザーディレクトリを返す機能を提供するモジュール。

### mod_alias

`Alias`, `Redirect`, `ScriptAlias` を提供するモジュール。

### mod_rewrite

URL の書き換え、すなわち内部リダイレクトを実現するためのモジュール。nginx でいう `rewrite` である。