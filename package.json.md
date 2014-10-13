このエントリでは、[WebModule/clone](https://github.com/uupaa/WebModule/blob/master/clone) コマンドが生成する package.json の読み解き方について説明します。

[Workflow](https://github.com/uupaa/WebModule/wiki/Workflow_ja) に従い WebModule/clone コマンドを実行すると、 MyExample.js/package.json が生成されます。

```sh
$ git clone git@github.com:uupaa/MyExample.js.git
$ cd MyExample.js
$ node ../WebModule/clone
```

生成された MyExample.js/package.json は以下のような内容になっています。

```json
{
  "name":           "uupaa.myexample.js",
  "version":        "0.0.0",
  "description":    "My first WebModule.",
  "url":            "https://github.com/uupaa/MyExample.js",
  "keywords":       ["GITHUB_USER_NAME", "WebModule"],
  "repository": {
    "type":         "git",
    "url":          "https://github.com/uupaa/MyExample.js.git"
  },
  "scripts": {
    "watch":        "node node_modules/uupaa.watch.js --verbose --action build",
    "build":        "node node_modules/uupaa.minify.js --verbose --strict --keep --pretty",
    "build-simple": "node node_modules/uupaa.minify.js --verbose --strict --keep --pretty --nowrap --simple",
    "build-release":"node node_modules/uupaa.minify.js --verbose --strict --module",
    "test":         "npm run test-node; npm run test-browser",
    "test-page":    "node node_modules/uupaa.test.js/bin/TestPage.js",
    "test-node":    "NODE_ENV=production NODE_PATH=lib node --harmony test/index.node.js",
    "test-browser": "open test/index.html",
    "lint":         "node node_modules/uupaa.plato.js; open lint/plato/index.html"
  },
  "x-build": {
    "files":        ["lib/MyExample.js"],
    "output":       "release/MyExample.min.js",
    "target":       ["all"],
    "label":        ["@dev"],
    "module": {
      "develop":    ["uupaa.valid.js"],
      "release":    []
    }
  },
  "dependencies": {
  },
  "devDependencies": {
    "uupaa.nodemodule.js": "",
    "uupaa.reflection.js": "",
    "uupaa.console.js": "",
    "uupaa.valid.js":   "",
    "uupaa.help.js":    "",
    "uupaa.task.js":    "",
    "uupaa.test.js":    "",
    "uupaa.watch.js":   "",
    "uupaa.plato.js":   "",
    "uupaa.minify.js":  ""
  },
  "lib":            "./lib/",
  "main":           "./index.js",
  "author":         "uupaa <uupaa.js@gmail.com>",
  "license":        "MIT",
  "contributors":   []
}
```

## Edit package.json

WebModule/clone コマンドで作成した package.json は、デフォルトの状態です。  
以下のプロパティを確認し必要に応じて修正してください。

```js
{
  "name":           "uupaa.myexample.js", // npm 名です。変更不要です
  "version":        "0.0.0",              // MyExample.js のバージョン番号です
  "description":    "...",                // モジュールの特徴を簡潔に説明する文言に差し替えてください
  "keywords":       [..., "WebModule"],   // npm search コマンドで検索するタグを指定します
  "x-build": {                            // モジュールのビルドに必要な情報です。後ほど詳しく説明します
    ...
  },
  "author":         "...",                // ユーザ名やメールアドレスを設定してください
  "license":        "MIT"                 // 適切なライセンスに変更してください
}
```

## Edit build settings

必要に応じて、package.json の `x-build` に、ビルドに必要な情報を追加します。


```js
{
  "x-build": {
    "source":       ["lib/MyExample.js"],       // ビルド対象のファイルを指定します
    "output":       "release/MyExample.min.js", // ビルド結果の出力先を指定します
    "target":       ["browser", "worker"],      // 動作ターゲットを`["node", "browser", "worker"]` や `["all"]` などで指定します
    "labels":       ["@dev", "@xbrowser"],      // ビルド対象のファイル内で使用している @label を列挙します
    "module": {
      "develop":    ["uupaa.valid.js"],         // 単体テストで必要となる外部依存モジュールの npm 名を列挙します
      "release":    ["uupaa.wmcache.js"]        // リリースビルドで必要となる外部依存モジュールの npm 名を列挙します
    }
  },
  "dependencies": {
    "uupaa.wmcache.js": ""
  }
}
```

- x-build.target には、モジュールの動作ターゲットを文字列の配列で指定します。
    - 使用可能な文字列は "all", "brower", "worker", "node" です。大文字小文字は区別しません
    - `["all"]` は `["browser", "worker", "node"]` と同じ意味になります。
    - `$ npm run test-page` コマンドは `x-build.target` を参照することで、そのモジュールをテストするためのテストページ( test/index.html や test/index.node.js )を自動的に生成しています。
- `x-build.module.develop` には、デバッグビルドに必要な外部依存モジュールを指定します。`npm run build` コマンドが参照します
- `x-build.module.release` には、リリースビルドに必要な外部依存モジュールを指定します。`npm run build-release` コマンドが参照します
- `x-build.module.develop` と `x-build.module.release` に WebModule をベースに作成された npm パッケージを追加すると、一緒にビルドします
    - 例: リリースビルドで WMCache.js と一緒にビルドするには
        1. release に "uupaa.wmcache.js" を追加します
        2. 忘れずに dependencies にも uupaa.wmcache.js を追加します
        3. 最後に `npm update` コマンドを実行し、WMCache.js を npm_modules に取得してください
- dependencies や devDependencies を編集した場合は忘れずに、`npm update` と `npm run test-page` コマンドを実行してください
    - `npm update` コマンド実行中にネットワークが切断した場合など、よくわからない状態に陥った場合は、一度 `rm -rf node_modules` を実行し、再度 `npm update` を行ってください。


## 依存する外部モジュールを dependencies と devDependencies に追加する

dependencies と devDependencies にモジュールを列挙しておくと、`npm run init` コマンドや `npm update` コマンド実行時に、npm パッケージのダウンロードとインストールが行われます。

開発中に使用する `npm run ***` コマンドは、以下の npm パッケージに依存しています。これらを devDependencies に指定する必要があります。

```js
{
  "dependencies": {
  },
  "devDependencies": {
    "uupaa.nodemodule.js": "",
    "uupaa.reflection.js": "",
    "uupaa.iphonesimulator.js": "",
    "uupaa.console.js": "",
    "uupaa.valid.js":   "",
    "uupaa.help.js":    "",
    "uupaa.task.js":    "",
    "uupaa.test.js":    "",
    "uupaa.watch.js":   "",
    "uupaa.plato.js":   "",
    "uupaa.minify.js":  "",
    "uupaa.webmoduleutility.js": ""
  },
}
```

dependencies と devDependencies を更新した場合は、`$ npm update; npm run test-page` コマンドを実行してください。  
このコマンドを実行することで、必要な外部モジュールの補填と、テストページ(test/index.html, test/index.node.js) の再生成が行われます。
