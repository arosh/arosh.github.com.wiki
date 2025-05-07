## 末尾のスラッシュの意味

> A trailing slash on the source changes this behavior to avoid creating an additional directory level at the destination. You can think of a trailing / on a source as meaning "copy the contents of this directory" as opposed to "copy the directory by name", but in both cases the attributes of the containing directory are transferred to the containing directory on the destination. In other words, each of the following commands copies the files in the same way, including their setting of the attributes of /dest/foo:
>
> 転送元パスの末尾のスラッシュは、転送先で追加のディレクトリ階層が作成されるのを避けるようにこの動作を変更します。転送元の末尾の / は、「このディレクトリの内容をコピーする」という意味であるのに対し、「ディレクトリを名前でコピーする」という意味だと考えることができます
>
> ```
> rsync -av /src/foo /dest
> rsync -av /src/foo/ /dest/foo
> ```

## 複雑怪奇な include, exclude の解釈

https://tech.nitoyon.com/ja/blog/2013/03/26/rsync-include-exclude/

## シンボリックリンクの転送

`--links --safe-links` を指定すると、シンボリックリンクは原則シンボリックリンクのままコピー、絶対パス指定のシンボリックリンクや親ディレクトリから抜け出すシンボリックリンクはスキップする。

https://download.samba.org/pub/rsync/rsync.1#SYMBOLIC_LINKS

## -a

`-rlptgoD` の意味である。

- --recursive, -r          recurse into directories
- --links, -l              copy symlinks as symlinks
- --perms, -p              preserve permissions
- --times, -t              preserve modification times
- --group, -g              preserve group
- --owner, -o              preserve owner (super-user only)
- -D                       same as --devices --specials