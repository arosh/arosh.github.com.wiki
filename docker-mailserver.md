https://docker-mailserver.github.io/docker-mailserver/v10.5/

## Included Services

https://github.com/docker-mailserver/docker-mailserver/blob/v10.5.0/README.md#included-services

* Postfix 当然必要
* Dovecot 要らないのかな。aliases が代用できるかどうかによる
  * これかな？ https://docker-mailserver.github.io/docker-mailserver/v10.5/config/user-management/aliases/
* Amavis, SpamAssassin, ClamAV スパム対策。いったん抜きで
* OpenDKIM, OpenDMARC 使わないと厳しいんだよなぁ…
* Fail2ban 使いたくなることがある
* Fetchmail 外部のメールサーバーのメールを集約できるらしい。要らない
* Postscreen, Postgrey これらもスパム対策

## msmtp

https://marlam.de/msmtp/msmtp.html

## setup.sh

https://github.com/docker-mailserver/docker-mailserver/blob/v10.5.0/setup.sh

設定ファイルのディレクトリの場所を指定する `-p` くらいしか有用なものはない。

```shell
sudo ./setup.sh -i docker.io/mailserver/docker-mailserver:10.5.0 help
```

docker-compose.yml を使うほうがいいな

## mailserver.env

```
      - ENABLE_SPAMASSASSIN=1
      - SPAMASSASSIN_SPAM_TO_INBOX=1
      - ENABLE_CLAMAV=1
      - ENABLE_FAIL2BAN=1
      - ENABLE_POSTGREY=1
      - ENABLE_SASLAUTHD=0
      - ONE_DIR=1
      - DMS_DEBUG=0
```
