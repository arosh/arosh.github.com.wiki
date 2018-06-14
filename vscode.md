```json
{
    "files.autoSave": "afterDelay",
    "editor.fontSize": 14,
    "editor.wordWrap": "on",
    "javascript.validate.enable": false,
    "flow.runOnEdit": false,
    "typescript.autoImportSuggestions.enabled": false,
    "workbench.colorTheme": "Visual Studio Dark",
    "explorer.confirmDragAndDrop": false
}
```

```json
{
    "files.autoSave": "afterDelay",
    "javascript.validate.enable": false,
    "typescript.autoImportSuggestions.enabled": false,
    "workbench.colorTheme": "Visual Studio Dark",
    "explorer.confirmDragAndDrop": false,
    "editor.fontSize": 14,
    "editor.fontFamily": "'Hack', 'Droid Sans Mono', 'monospace', monospace, 'Droid Sans Fallback'"
}
```

## tsconfig.json

`noImplicitAny` はモジュールのimport時に型定義ファイルが必須になるので、ゆるく導入するなら難しい。

`strictNullChecks` は有効にする価値がある。

* https://blog.yux3.net/entry/2017/07/18/110000
* https://blog.yux3.net/entry/2017/02/05/000805

## 型定義ファイルの書き方

* http://developer.hatenastaff.com/entry/2016/06/27/140931

## typescriptでJavaScriptをチェックする

* https://qiita.com/terrierscript/items/a9826bc58d550d1b2764
* https://code.visualstudio.com/docs/languages/jsconfig
* https://github.com/Microsoft/TypeScript/wiki/Type-Checking-JavaScript-Files

## JSDocの書き方

* https://github.com/Microsoft/TypeScript/wiki/JSDoc-support-in-JavaScript