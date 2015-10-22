環境: Ubuntu14.04(amd64), Lua5.2

### 準備

```
sudo apt-get install liblua5.2-dev
```

### 重要な情報源

* [Lua 5.2 Reference Manual](http://www.lua.org/manual/5.2/index.html#index)
* [良いもの。悪いもの。 Lua基礎文法最速マスター](http://handasse.blogspot.com/2010/02/lua.html) - いつものアレ
* [ドットインストール Lua入門](http://dotinstall.com/lessons/basic_lua) - 参考リンク一覧も便利
* [lua-users wiki: Lua Faq](http://lua-users.org/wiki/LuaFaq)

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

* `lua.hpp`の実態は`lua.h`、`lualib.h`、`lauxlib.h`をincludeしているだけ。
* `lua_close(L);`は[無くてもだいたいOK](http://www.lua.org/manual/5.2/manual.html#lua_close)。
* `LUA_USE_APICHECK`を付けると[スタックのインデックスのチェックをしてくれる](
http://lua-users.org/wiki/BindingCodeToLua)。
* `luaL_`で始まる関数は[auxiliary library](http://www.lua.org/manual/5.2/manual.html#5)と呼ばれているもので、`lauxlib.h`をincludeすると使える高レベルな関数群である。`lua_`で始まっているものよりも、こちらを優先して使うほうが良い。
  * `lua_tostring`の代わりに`luaL_checkstring`を使ったり、`lua_tonumber`の代わりに`lua_checkint`を使ったりしたほうが良いだろう。
  * `luaL_tolstring`を使ったら`dump_stack`の実装が簡単になりそうな気もする。

### スタックの表示

車輪の再発明感が半端無いが、一応実装してみた。

```cpp
void dump_stack(lua_State *L) {
  using std::cerr;
  using std::endl;

  cerr << "[Lua]" << endl;;
  int size = lua_gettop(L);
  for(int i = size; i >= 1; --i) {
    cerr << "[" << i << "] ";

    int type = lua_type(L, i);
    switch(type) {
      case LUA_TBOOLEAN:
        cerr << (lua_toboolean(L, i) ? "true" : "false");
        break;

      case LUA_TNUMBER:
        cerr << lua_tonumber(L, i);
        break;

      case LUA_TSTRING:
        cerr << "\"" << lua_tostring(L, i) << "\"";
        break;

      case LUA_TNIL:
        cerr << "nil";
        break;
    }

    cerr << endl;
  }
}
```

### おまじない

Luaは存在していない変数へのアクセスがあったとき、その変数をグローバル変数として扱うので、そのまま使うと闇不可避。

`require("strict")`を先頭で宣言しておくのが良いだろう。

参考: [「SDL + OpenGL でゲームプログラム」講座 Luaスクリプトの実行](http://hyakuren-soft.sakura.ne.jp/games_html/lua_basic_page.html)

### LuaのBinding

LuaのBindingは[Wikiで無数に列挙されている](http://lua-users.org/wiki/BindingCodeToLua)が、Ubuntuの標準リポジトリでは以下のものしか見つからなかった（簡単にしか探していないので，ちゃんと探せば見つかるかもしれない）．

* luabind
* tolua
* tolua++