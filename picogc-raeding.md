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

コンストラクタとデストラクタで`gc->scope_`を更新する。

### `gc_emitter`

https://github.com/kazuho/picogc/blob/master/picogc/util.h

ログ等の出力を行うクラスのインターフェース。`picogc.h`の中では具体的な実装は無い。

