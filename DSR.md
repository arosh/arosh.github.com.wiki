## arp_announce

ARP announcement (a.k.a. GARP) で広報する IP アドレスを制御する。

* デフォルトの 0 では、すべてのインターフェースから自身が持つすべての IP アドレスを広報する
* 1 にすると、サブネットが適合しない IP アドレスは広報しない
* 2 にすると、そのインターフェースが持っていない IP アドレスは広報しない

DSR では VIP を lo につけるが、それを eth0 から広報されると困るので arp_announce = 2 にする必要がある。

## arp_ignore

ARP request が来た時の応答を制御する。

* デフォルトの 0 では、自身が持っている IP アドレスについての問い合わせは、どのインターフェースについても応答する
* 1 では、そのインターフェースに設定された IP アドレスについてのみ応答する
* 2～8 では、もっと厳しい制限が付く

DSR では lo につけられた VIP の問い合わせを eth0 で応答すると困るので arp_ignore = 1 以上にする必要がある。

## rp_filter

ルーターのような挙動を制限する設定。Linux カーネルのデフォルトでは 0 なのだが、少なくとも Ubuntu 20.04 では 2 になっている。

https://mano.xyz/2008/

## /proc/sys/net/ipv4/conf/{default,all}

default は新たに追加されたインターフェースのデフォルト設定を提供する。

all はインターフェースごとの明示的な設定が行われなかった場合のフォールバックを提供する。

https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/6/html/deployment_guide/s2-proc-dir-sys

## References

* https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt
* http://www.austintek.com/LVS/LVS-HOWTO/HOWTO/LVS-HOWTO.arp_problem.html
* https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/kernel_administration_guide/what_tunables_can_be_controlled
