入れてるプラグイン

* [TSLint](https://marketplace.visualstudio.com/items?itemName=eg2.tslint)
* [Go](https://marketplace.visualstudio.com/items?itemName=lukehoban.Go)

```json
// Place your settings in this file to overwrite the default settings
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
    "tslint.validateWithDefaultConfig": true
}
```