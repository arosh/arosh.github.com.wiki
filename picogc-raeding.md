https://github.com/kazuho/picogc

### `gc_scope`

https://github.com/kazuho/picogc/blob/master/picogc.h#L198

picogcではGCのルートオブジェクトを複数持つことができるようになっているが，現在使われているルートオブジェクトが簡単に得られると便利である。`gc_scope`はコンストラクタで現在のルートオブジェクトを保存，新しいルートオブジェクトで上書きし，デストラクタで古いルートオブジェクトを復元する。

簡単に言うと，ルートオブジェクトを複数持つ必要が無いならば，`gc`オブジェクトを作った直後に`gc_scope(&gc);`するだけでよい。

### `_globals`

https://github.com/kazuho/picogc/blob/master/picogc.h#L175

グローバル変数でODRを回避したいんだと思う…

### `scope`

https://github.com/kazuho/picogc/blob/master/picogc.h#L288

コンストラクタとデストラクタで`gc->scope_`を更新する。コンストラクタが呼び出されてからデストラクタで呼び出されるまでに作られたオブジェクトのマーキングを処理。

### `gc_emitter`

https://github.com/kazuho/picogc/blob/master/picogc/util.h

ログ等の出力を行うクラスのインターフェース。`picogc.h`の中では具体的な実装は無い。

### `local`

https://github.com/kazuho/picogc/blob/master/picogc.h#L275

GCの管理下に入るオブジェクトは登録作業が必要だが，明示的に`register(&obj)`みたいなのを呼ぶ設計はミスが起こりやすいので，補助するクラスが用意されている。中では`_acquire_local_slot()`を呼んでいるだけ。

### `scope.close`

初期のバージョンでは引数は`picogc::local`だったが，途中からポインタに変わった。

https://github.com/kazuho/picogc/commit/e76bdde1ece41d8a675817eb29286c1ba25ca447