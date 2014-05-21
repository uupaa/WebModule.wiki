`node ../WebModule/clone GITHUB_USER_NAME` コマンドで作成したモジュール(MyWebModule)の package.json は、以下のようになっています。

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

## WebModule の npm パッケージ名について

npm で管理しているパッケージ名は、npm 全体でユニークな名前にする必要があります。  
既に [npmjs.org](https://www.npmjs.org/) に登録済みの名前は package.json の name に設定できません(npm publish の段階でエラーになります)。  

ここで問題になるのは、以下の制限です。

- 大抵の名前は、既にどこかの誰かに取得されています
- name に利用可能な文字種は a から z, 0 から 9, ドットとアンダーバーだけです(アルファベットの大文字は利用できません)

WebModule では、パッケージ名の先頭部分に、GitHubのユーザ名をプリフィクスとして追加し、ユニークな npm パッケージ名にすることをお勧めします。

```js
{
  "name": "example"       // 既に存在するためエラーになります
}
```
```js
{
  "name": "uupaa.example" // ユーザ名を先頭に追加することでユニークになります
}
```

## モジュールの情報を書き換える

WebModule をベースに作成したモジュールの package.json は、デフォルトの状態です。  
恐らくは name, version, description, keywords, author, [x-build.target](#x-buildtarget) などを修正する必要があるでしょう。

```js
{
  "name":           "uupaa.mywebmodule.js",
  "version":        "0.0.3",            // major.minor.patch のバージョン番号です。互換性を破壊する変更を行った場合は major を +1 します
  "description":    "...",              // モジュールの特徴を簡潔に説明します
  "keywords":       [..., "WebModule"], // npm search コマンド用の検索ワードを指定します。ここには必ず "WebModule" を入れてください
  "author":         "...",              // ユーザ名やメールアドレスを設定します
  "license":        "MIT"               // 適切なライセンスに変更してください
}
```

<a id="wiki-build" name="wiki-build"></a>
## ビルドに必要な情報を追加する

必要に応じて、package.json の `x-build` に、ビルドするために必要なソースコードのパスを追加します。

- `x-build.files` には、node, worker, browser で共通の入力ファイル(ビルドするファイル)を指定します
- `x-build.output` には 出力ファイルを指定します
- `x-build.target` には 動作する環境を文字列の配列で指定します
- `x-build.labels` には x-build.files に指定したソースコード内で使用している @ラベル を列挙します
- `x-build.module.develop` には、デバッグビルド時に必要となる外部依存モジュール名を指定します
    - ソースコード内で、Valid(...) を使っている場合は、uupaa.valid.js を指定する必要があります
- `x-build.module.release` には、リリースビルド時に必要となる外部依存モジュール名を指定します

```js
  "x-build": {
    "files":        ["lib/MyWebModule.js"],
    "output":       "release/MyWebModule.min.js",
    "target":       ["all"]
    "labels":       ["@dev"],
    "module": {
      "develop":    ["uupaa.valid.js"],
      "release":    []
    }
  },
```

## x-build.target

動作ターゲットを文字列の配列で指定します。  
使用可能な文字列は "all", "brower", "worker", "node" です。大文字小文字は区別しません。

| target    | mean      |
|-----------|-----------|
| "all"     | Same meaning `["browser", "worker", "node"]`  |
| "browser" | This WebModule run at Browser.    |
| "worker"  | This WebModule run at WebWorkers. |
| "node"    | This WebModule run at Node.js.    |

以下のように指定すると、ブラウザとワーカーで動作する WebModule になります。

```js
  "x-build": {
    "files":        ["lib/MyWebModule.js"],
    "output":       "release/MyWebModule.min.js",
    "target":       ["browser", "worker"]
  },
```

`$ npm run test-page` コマンドは、 x-build.target を参照することで、そのモジュールをテストするためのテストページ( test/index.html や test/index.node.js )を自動的に生成しています。  
x-build.target が不正な場合は、必要なモジュールが読み込まれないためにテストが失敗してしまうテストページが生成される事になります。


## 依存する外部モジュールを dependencies と devDependencies に追加する

必要に応じて、package.json の dependencies と devDependencies に外部モジュールを追加します。

```js
{
  "dependencies": {
    // ここに追加します
  },
  "devDependencies": {
    // ここに追加します
  }
}
```

dependencies と devDependencies を更新した場合は、`$ npm update; npm run test-page` コマンドを実行してください。  
このコマンドを実行することで、必要な外部モジュールの補填と、テストページ(test/index.html, test/index.node.js) の再生成が行われます。

### 手動で外部モジュールを追加する

`$ npm run test-page` コマンドを使わずに、手動で外部モジュールを追加する場合は以下のようにしてください。

```html
    <!DOCTYPE html><html><head><title>test</title>
    <meta charset="utf-8"></head><body>

    <script id="worker" type="javascript/worker">
    onmessage = function(event) {
        var baseDir = event.data.baseDir;

        importScripts(baseDir + "../node_modules/uupaa.console.js/lib/Console.js");
        importScripts(baseDir + "../node_modules/uupaa.valid.js/lib/Valid.js");
        importScripts(baseDir + "../node_modules/uupaa.help.js/lib/Help.js");
        importScripts(baseDir + "../node_modules/uupaa.task.js/lib/Task.js");
        importScripts(baseDir + "../node_modules/uupaa.test.js/lib/Test.js");
        // ここに追加します
        importScripts(baseDir + "../lib/MyWebModule.js");
        importScripts(baseDir + "../release/MyWebModule.min.js");
        importScripts(baseDir + "./test.js");

        self.postMessage({ error: self.errorMessage || "" });
    };
    </script>

    <script src="../node_modules/uupaa.valid.js/lib/Valid.js"></script>
    <script src="../node_modules/uupaa.help.js/lib/Help.js"></script>
    <script src="../node_modules/uupaa.task.js/lib/Task.js"></script>
    <script src="../node_modules/uupaa.test.js/lib/Test.js"></script>
    // ここに追加します
    <script src="../lib/MyWebModule.js"></script>
    <script src="../release/MyWebModule.min.js"></script>
    <script src="./test.js"></script>
    </body></html>
```

```js
    require("uupaa.vlaid.js");
    require("uupaa.task.js");
    require("uupaa.test.js");
    // ここに追加します
    require("../lib/MyWebModule.js");
    require("../release/MyWebModule.min.js");
    require("./test.js");
```

[Device.js/test/](https://github.com/uupaa/Device.js/tree/master/test) も参考にしてください。