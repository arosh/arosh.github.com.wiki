## curl (60)

ダウンロードしようとしているファイルを wget などを使って `.cache/Homebrew/` に置いておく

## curl (77)

```
curl: (77) error setting certificate verify locations:
  CAfile: ~/.linuxbrew/etc/openssl/cert.pem
  CApath: ~/.linuxbrew/etc/openssl/certs
```

```
$ wget https://curl.haxx.se/ca/cacert.pem
$ mv cacert.pem ~/.linuxbrew/etc/openssl
```