Nginx の設定ファイルは手続き型言語のように上から下に解釈されるわけではない。ほとんどの設定項目については意識しなくても問題ないのだが、if は非直感的な挙動をしがちである。
以下のように公式に「If は邪悪」とすら言われている。

https://www.nginx.com/resources/wiki/start/topics/depth/ifisevil/

そうは言っても if を使った複雑な制御はしばしば必要となってしまうことがある。ここでは非直感的な挙動を解釈可能にするための最小限の知識と、なるべく安全な if の取り扱い方法について述べる。

## 挙動を解釈するための知識

### if はディレクティブのようなものを作る

Nginx の設定には、ドキュメントに "if and only if there are no" という記載のある設定項目が多数存在する。

[Nginx どハマりどころ N 選](https://qiita.com/weakboson/items/cc3945dad1b0bff7edc7#%E7%AC%AC1%E4%BD%8D-if-and-only-if-there-are-no-%E5%A4%A7%E6%9D%89)

これは上位のディレクティブでの設定に加えて下位のディレクティブで設定を追加しようとすると上位のディレクティブでの設定が無かったことにされるというものである。

```

```

[How nginx "location if" works](http://agentzh.blogspot.com/2011/03/how-nginx-location-if-works.html) より

### if が解釈されるタイミングは結構早い

if は [ngx_http_rewrite_module](https://nginx.org/en/docs/http/ngx_http_rewrite_module.html) に含まれる機能である。

nginx の設定は上から順に解釈されるわけではなく、モジュールごとに決められた優先順位の順番で解釈される。そして ngx_http_rewrite_module の優先順位は結構早い。