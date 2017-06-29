http://blog.cybozu.io/entry/2016/01/06/080000

## WordPress用に縮小する

```
mogrify -resize 25% -strip *.jpg
```

ファイルサイズを2MBに収めるだけなら`-resize 50%`でも十分だが，高解像度すぎていろいろ危ない気がする。

`-strip`はEXIFの削除。

`*.jpg`の位置はとても重要。`-resize 25% -strip`の前に置いてはいけない。

## PSDからfaviconの作成

```
convert ./resources/bus-side-view.psd -background none -gravity center -resize 1600x1600 -extent 1920x1920 png:- | convert png:- -define icon:auto-resize public/favicon.ico
```