WebModule を元に作成したモジュールの package.json は、以下のようになっています。

```json
{
  "name":           "uupaa.foo.js",
  "version":        "0.0.3",
  "description":    "The WebModule is module template for Mobile Web Application.",
  "url":            "https://github.com/uupaa/Foo.js",
  "keywords":       ["Foo", "util", "uupaa", "WebModule"],
  "repository": {
    "type":         "git",
    "url":          "https://github.com/uupaa/Foo.js.git"
  },
  "scripts": {
    "watch":        "node node_modules/uupaa.watch.js --verbose --action build ./lib/Foo.js",
    "build":        "node node_modules/uupaa.minify.js --module all --output ./lib/Foo.min.js --verbose --keep --pretty",
    "build-simple": "node node_modules/uupaa.minify.js --module all --output ./lib/Foo.min.js --verbose --keep --pretty --nowrap --simple",
    "build-release":"node node_modules/uupaa.minify.js --module all --output ./lib/Foo.min.js --verbose",
    "tsc":          "tsc -m commonjs -d ./alt/Foo.ts; cp -f ./alt/Foo.js ./lib/Foo.js; npm run build-simple",
    "test":         "NODE_ENV=production NODE_PATH=lib node --harmony test/index.node.js; open test/index.html",
    "lint":         "node lint/plato.js; open lint/plato/index.html"
  },
  "build": {
    "all": { "lib/Foo.js": "" },
    "node": { },
    "worker": { },
    "browser": { }
  },
  "dependencies": {
  },
  "devDependencies": {
    "uupaa.valid.js":   "",
    "uupaa.help.js":    "",
    "uupaa.task.js":    "",
    "uupaa.test.js":    "",
    "uupaa.watch.js":   "",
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
- name に利用可能な文字種は aからz, 0から9, ドットとアンダーバーだけです(アルファベットの大文字は利用できません)

パッケージ名には、先頭部分にユーザ名などのプリフィクスを付与し、ユニークな名前にすることをおすすめします。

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

WebModule を元に作成したモジュールは、必要に応じて package.json の情報を修正してください。  
恐らくは name, version, description, keywords, author などを修正する必要があるでしょう。

```js
{
  "name":           "uupaa.foo.js",     // aからz, 0から9, ドットとアンダーバーが利用できます
  "version":        "0.0.3",            // major.minor.patch のバージョン番号です。互換性を破壊する変更を行った場合は major を +1 します
  "description":    "...",              // モジュールの特徴を簡潔に説明します
  "keywords":       [..., "WebModule"], // npm search コマンド用の検索ワードを指定します。ここには必ず "WebModule" を入れてください
  "author":         "...",              // ユーザ名やメールアドレスを設定します
  "license":        "MIT"               // 適切なライセンスに変更してください
}
```

<a id="wiki-build" name="wiki-build"></a>
## ビルドに必要な情報を追加する

必要に応じて、package.json の `build` に、ビルドするために必要なソースコードのパスを追加します。

`build.all` には、node, worker, browser で共通のファイルを記述し、  
`build.node` には `npm run build --module node` で必要となるファイルを記述します。

```js
{
  "build": {
    "all": { "lib/Foo.js", "" },   // npm run build --module all でビルドするファイルを指定します
    "node": { },                   // npm run build --module node でビルドするファイル(差分)を指定します
    "worker": { },                 // npm run build --module worker でビルドするファイル(差分)を指定します
    "browser": { }                 // npm run build --module browser でビルドするファイル(差分)を指定します
  }
}
```

## 依存する外部モジュールを dependencies に追加する

必要に応じて、package.json の dependencies に外部モジュールを追加します。

```js
{
  "dependencies": {
    // ここに追加します
  }
}
```

dependencies に外部モジュールを追加した場合は、追加した外部モジュールを test/index.html,  test/index.node.js にも追加します。

```html
    <!DOCTYPE html><html><head><title>test</title>
    <meta charset="utf-8"></head><body>

    <script id="worker" type="javascript/worker">
    onmessage = function(event) {
        var baseDir = event.data.baseDir;

        importScripts(baseDir + "../node_modules/uupaa.valid.js/lib/Valid.js");
        importScripts(baseDir + "../node_modules/uupaa.help.js/lib/Help.js");
        importScripts(baseDir + "../node_modules/uupaa.task.js/lib/Task.js");
        importScripts(baseDir + "../node_modules/uupaa.test.js/lib/Test.js");
        // ここに追加します
        importScripts(baseDir + "../lib/Foo.js");
        importScripts(baseDir + "../lib/Foo.min.js");
        importScripts(baseDir + "./test.js");

        self.postMessage({ error: self.errorMessage || "" });
    };
    </script>

    <script src="../node_modules/uupaa.valid.js/lib/Valid.js"></script>
    <script src="../node_modules/uupaa.help.js/lib/Help.js"></script>
    <script src="../node_modules/uupaa.task.js/lib/Task.js"></script>
    <script src="../node_modules/uupaa.test.js/lib/Test.js"></script>
    // ここに追加します
    <script src="../lib/Foo.js"></script>
    <script src="../lib/Foo.min.js"></script>
    <script src="./test.js"></script>
    </body></html>
```

```js
    require("uupaa.vlaid.js");
    require("uupaa.task.js");
    require("uupaa.test.js");
    // ここに追加します
    require("../lib/Foo.js");
    require("../lib/Foo.min.js");
    require("./test.js");
```

[Device.js/test/](https://github.com/uupaa/Device.js/tree/master/test) も参考にしてください。
