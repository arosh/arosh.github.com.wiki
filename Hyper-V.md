## 内部仮想スイッチの IP アドレス帯を固定する

* https://hnakamur.github.io/blog/2019/10/28/static-ip-address-with-hyper-v-nat/
* https://4thsight.xyz/301
* https://www.atmarkit.co.jp/ait/articles/1612/16/news039.html

```powershell
New-VMSwitch -SwitchName "WinNAT" -SwitchType Internal
Get-NetAdapter
New-NetIPAddress -IPAddress 172.31.255.1 -PrefixLength 24 -InterfaceIndex $ifIndex
New-NetNAT -Name "WinNAT" -InternalIPInterfaceAddressPrefix 172.31.255.0/24
```