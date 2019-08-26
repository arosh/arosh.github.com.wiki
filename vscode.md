```json
{
    "[yaml]": {
        "editor.defaultFormatter": "redhat.vscode-yaml"
    },
    "editor.wordWrap": "on",
    "explorer.confirmDelete": false,
    "explorer.confirmDragAndDrop": false,
    "files.autoSave": "afterDelay",
    "files.eol": "\n",
    "files.insertFinalNewline": true,
    "files.trimFinalNewlines": true,
    "git.autofetch": true,
    "git.enableSmartCommit": true,
    "terminal.integrated.commandsToSkipShell": [
        "-workbench.action.quickOpen"
    ],
    "typescript.suggest.autoImports": false,
    "yaml.format.enable": true,
    "yaml.format.singleQuote": true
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

## Extension

* ms-vscode.cpptools
* peterjausovec.vscode-docker
* editorconfig.editorconfig
* dbaeumer.vscode-eslint
* ms-vscode.go
* eg2.vscode-npm-script
* esbenp.prettier-vscode
* ms-python.python
* richie5um2.vscode-sort-json
* redhat.vscode-yaml
