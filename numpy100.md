[﻿100 numpy exercises](http://www.labri.fr/perso/nrougier/teaching/numpy.100/)

### 4

`np.info(・)` でヘルプが読める。オブジェクトを渡せばdocstringが読める (これはIPythonで?をつけた時と同じ)。文字列を渡せばNumPyのdocstringから検索してくれる。

https://docs.scipy.org/doc/numpy/reference/generated/numpy.info.html

### 27

`numpy.ndarray.flags` にはいろいろなフラグが設定できる。`writeable` を `False` にすれば書き換えができなくなる。

https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.flags.html

### 30

`numpy.meshgrid`

> meshgrid is very useful to evaluate functions on a grid.

https://docs.scipy.org/doc/numpy/reference/generated/numpy.meshgrid.html

### 35

Structured arraysという機能で構造体の配列が作れる。

https://docs.scipy.org/doc/numpy/user/basics.rec.html

### 39

`numpy.ndenumerate`, `numpy.ndindex`

### 41

`numpy.put`

### 51

`numpy.einsum`

### 55

`numpy.roll` rotateする

https://docs.scipy.org/doc/numpy/reference/generated/numpy.roll.html

`numpy.ndarray.view`

https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.view.html