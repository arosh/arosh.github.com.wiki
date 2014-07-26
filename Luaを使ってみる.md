環境: Ubuntu 14.04 amd64

### 準備

```
sudo apt-get install liblua5.2-dev
```

### 重要な情報源

* [ReferenceのIndex](http://www.lua.org/manual/5.2/index.html#index)
* [良いもの。悪いもの。 Lua基礎文法最速マスター](http://handasse.blogspot.com/2010/02/lua.html) - いつものアレ
* [ドットインストール Lua入門](http://dotinstall.com/lessons/basic_lua) - 参考リンク一覧も便利

### まずはHelloWorld

```cpp
// hello.cpp
#include <iostream>
#include <lua5.2/lua.hpp>

int main() {
  lua_State *L = luaL_newstate();
  luaL_openlibs(L);
  int err = luaL_dofile(L, "hello.lua");
  if(err) {
    const char *lua_message = lua_tostring(L, -1);
    std::cerr << "[Lua] " << lua_message << std::endl;
  }
}
```

```lua
-- hello.lua
print("Hello, world!")
```

```make
# Makefile
CXXFLAGS=-DLUA_USE_APICHECK -std=c++11 -Wall -Wextra -g
LDLIBS=-llua5.2
```

* `lua.hpp`の実態は`lua.h`、`lualib.h`、`lauxlib.h`をincludeしているだけ
* `lua_close(L);`は[無くてもだいたいOK](http://www.lua.org/manual/5.2/manual.html#lua_close)
* `LUA_USE_APICHECK`を付けると[スタックのインデックスのチェックをしてくれる](
http://lua-users.org/wiki/BindingCodeToLua)

### おまじない

Luaは存在していない変数へのアクセスがあったとき、その変数をグローバル変数として扱うので、そのまま使うと闇不可避。

`require("strict")`を先頭で宣言しておくのが良いだろう。

参考: [「SDL + OpenGL でゲームプログラム」講座 Luaスクリプトの実行](http://hyakuren-soft.sakura.ne.jp/games_html/lua_basic_page.html)

### LuaのBinding

LuaのBindingは[Wikiで無数に列挙されている](http://lua-users.org/wiki/BindingCodeToLua)が、Ubuntuのリポジトリで管理されているのは以下のものくらいしか無かった。

* luabind
* tolua
* tolua++
