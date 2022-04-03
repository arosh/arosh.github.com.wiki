https://docker-mailserver.github.io/docker-mailserver/v10.5/

## Included Services

https://github.com/docker-mailserver/docker-mailserver/blob/v10.5.0/README.md#included-services

* Postfix 当然必要
* Dovecot 要らないのかな。aliases が代用できるかどうかによる
  * これかな？ https://docker-mailserver.github.io/docker-mailserver/v10.5/config/user-management/aliases/
* Amavis, SpamAssassin, ClamAV スパム対策。いったん抜きで
* OpenDKIM, OpenDMARC いったん省略してもよい
* Fail2ban 使いたくなることがある
* Fetchmail 外部のメールサーバーのメールを集約できるらしい。要らない
* Postscreen, Postgrey これらもスパム対策

## msmtp

https://marlam.de/msmtp/msmtp.html