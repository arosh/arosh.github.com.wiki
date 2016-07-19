入れてるプラグイン

* [TSLint](https://marketplace.visualstudio.com/items?itemName=eg2.tslint)
* [Go](https://marketplace.visualstudio.com/items?itemName=lukehoban.Go)
* [C/C++ Clang](https://marketplace.visualstudio.com/items?itemName=mitaki28.vscode-clang)

```
{
    // GoプラグインのREADMEを参照
    "files.autoSave": "afterDelay",

    "editor.fontSize": 14,

    "editor.wrappingColumn": 0,

    // テンプレートエンジン用
    "files.associations": {
        "*.ejs": "html"
    },

    // TSLintの設定として，とりあえずデフォルト設定を使ってみる
    "tslint.validateWithDefaultConfig": true,

    "clang.cxxflags": ["-std=gnu++1z"]
}
```