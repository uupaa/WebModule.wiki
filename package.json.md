このエントリでは、[WebModule/clone](https://github.com/uupaa/WebModule/wiki/WebModuleWorkflow#clone) コマンドが生成する package.json の読み解き方について説明します。

WebModule/clone を実行すると、 MyWebModule/package.json が生成されます。

```sh
$ git clone git@github.com:uupaa/MyWebModule.js.git
$ cd MyWebModule
$ node ../WebModule/clone GITHUB-USER-NAME
```

生成された MyWebModule/package.json は以下のような内容になっています。

```json
{
  "name":           "uupaa.mywebmodule.js",
  "version":        "0.0.1",
  "description":    "Module template for Mobile Web Application.",
  "url":            "https://github.com/uupaa/MyWebModule.js",
  "keywords":       ["WebModule"],
  "repository": {
    "type":         "git",
    "url":          "https://github.com/uupaa/MyWebModule.js.git"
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
    "files":        ["lib/MyWebModule.js"],
    "output":       "release/MyWebModule.min.js",
    "target":       ["all"],
    "labels":       ["@dev"],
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

package.json を眺めているうちに、1つのモジュールに2つの名前(MyWebModule.js, uupaa.mywebmodule.js)が存在することに気がついた方もいると思います。

MyWebModule は github のリポジトリ名で、uupaa.mywebmodule.js は npm に登録するための名前です。
詳しくは、[モジュール名](https://github.com/uupaa/WebModule/wiki/ModuleName)を参照してください。

## package.json を修正する

WebModule/clone で作成した package.json は、デフォルトの状態です。  
version, description, keywords, author, x-build を修正する必要があります。

```js
{
  "name":           "uupaa.mywebmodule.js", // npm 名です。変更不要です
  "version":        "0.0.3",            // semver です
  "description":    "...",              // モジュールの特徴を簡潔に説明する文言に差し替えてください
  "keywords":       [..., "WebModule"], // npm search コマンド用の検索ワードを指定します。検索用に "WebModule" を入れてください
  "x-build": {                          // モジュールのビルドに必要な情報です。後ほど詳しく説明します
    ...
  },
  "author":         "...",              // ユーザ名やメールアドレスを設定してください
  "license":        "MIT"               // 適切なライセンスに変更してください
}
```

<a id="wiki-build" name="build"></a>
## ビルドに必要な情報を追加する

必要に応じて、package.json の `x-build` に、ビルドに必要な情報を追加します。


```js
{
  "x-build": {
    "files":        ["lib/MyWebModule.js"],       // ビルド対象のファイルを指定します
    "output":       "release/MyWebModule.min.js", // ビルド結果の出力先を指定します
    "target":       ["all"],                      // 動作ターゲットを`["node", "browser", "worker"]` や `["all"]` などで指定します
    "labels":       ["@dev"],                     // ビルド対象のファイル内で使用している @label を列挙します
    "module": {
      "develop":    ["uupaa.valid.js"],           // 単体テストで必要となる外部依存モジュールの npm 名を列挙します
      "release":    []                            // リリースビルドで必要となる外部依存モジュールの npm 名を列挙します
    }
  },
}
```

- `x-build.module.develop` には、`npm run build` や `npm run build-simple` といった単位体テスト用のビルドに必要となる外部依存モジュールを列挙します
    - ソースコード内で、Valid(...) を使っている場合は、`["uupaa.valid.js"]` を指定します
    ```js
    // lib/MyWebModule.js

    //{@dev
    var Valid = global["Valid"] || require("uupaa.valid.js");
    //}@dev
    var DataType = global["DataType"] || require("uupaa.datatype.js");
    ```

- `x-build.module.release` には、リリースビルド(`npm run build-release`)で必要となる外部依存モジュールを列挙します
    - ソースコード内で、DataType(...) を使っている場合は、`["uupaa.datatype.js"]` を指定します



## x-build.target

モジュールの動作ターゲットを文字列の配列で指定します。

使用可能な文字列は "all", "brower", "worker", "node" です。大文字小文字は区別しません。  
`["all"]` は `["browser", "worker", "node"]` と同じ意味になります。

以下のように指定すると、ブラウザとワーカーで動作する WebModule になります。

```js
{
  "x-build": {
    "target":       ["browser", "worker"]
  },
}
```

`$ npm run test-page` コマンドは、 x-build.target を参照することで、そのモジュールをテストするためのテストページ( test/index.html や test/index.node.js )を自動的に生成しています。  


## 依存する外部モジュールを dependencies と devDependencies に追加する

dependencies と devDependencies にモジュールを列挙しておくと、npm install または npm update でダウンロードとインストールが行われます。

開発者が使用する `npm run ***` コマンドは、uupaa.watch.js, uupaa.minify.js, uupaa.test.js, uupaa.plato.js を使用しています。これらを devDependencies に指定する必要があります。

```js
{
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
}
```

dependencies と devDependencies を更新した場合は、`$ npm update; npm run test-page` コマンドを実行してください。  
このコマンドを実行することで、必要な外部モジュールの補填と、テストページ(test/index.html, test/index.node.js) の再生成が行われます。