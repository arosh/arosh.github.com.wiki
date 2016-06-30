### WordPress用に縮小する

```
mogrify -resize 25% -strip *.jpg
```

ファイルサイズを2MBに収めるだけなら`-resize 50%`でも十分だが，高解像度すぎていろいろ危ない気がする。

`-strip`はEXIFの削除。

`*.jpg`の位置はとても重要。`-resize 25% -strip`の前に置いてはいけない。