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

https://blog.yux3.net/entry/2017/07/18/110000