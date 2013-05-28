区間に対して値を加える操作はBITを2つ使うことによって効率的に行えます。

以下のような操作を実装したBITを2つ作り、bit0、bit1とします。

* bit::add(i,x) → 0-indexedでのi番目の要素にxを足す
* bit::sum(i) → [0, i) の合計を返す

次に、区間に対する操作を実装した関数を実装します。[l, r)にxを足す関数をadd(l, r, x)、[l, r)の和を計算する関数をsum(l, r)とします。

#### add(l, r, x)

* bit0.add(l, -x * l);
* bit1.add(l, x);
* bit0.add(r, x * r);
* bit1.add(r, -x);

#### sum(l, r)

* bit0.sum(r) + r*bit1.sum(r) - bit0.sum(l) - l*bit1.sum(l);
