このエントリでは、[WebModule/run/setup](https://github.com/uupaa/WebModule/blob/master/run/setup.js) コマンドが生成する package.json の読み解き方について説明します。

[Workflow](https://github.com/uupaa/WebModule/wiki/Workflow_ja) に従い WebModule/run/setup コマンドを実行すると、 MyExample.js/package.json が生成されます。

```sh
$ git clone git@github.com:uupaa/MyExample.js.git
$ cd MyExample.js
$ node ../WebModule/run/setup
```

生成された MyExample.js/package.json は以下のようになっています。

以下のキーワードは、setupコマンド実行時に置換が行われます。

| Keyword                   | 置換後の内容                                |
|---------------------------|---------------------------------------------|
| GITHUB_USER_NAME          | GitHubユーザ名                              |
| LOWER_REPOSITORY_FULLNAME | GitHubのリポジトリ名(小文字化)              |
| DESCRIPTION               | GitHubで設定した description                |
| REPOSITORY_FULLNAME       | GitHubのリポジトリ名(フルネーム)            |
| REPOSITORY_NAME           | GitHubのリポジトリ名(拡張子を省略した名前)  |

```json
{
  "name":           "GITHUB_USER_NAME.LOWER_REPOSITORY_FULLNAME",
  "version":        "0.0.0",
  "description":    "DESCRIPTION",
  "url":            "https://github.com/GITHUB_USER_NAME/REPOSITORY_FULLNAME",
  "keywords":       ["GITHUB_USER_NAME", "WebModule", "Unstable"],
  "repository": {
    "type":         "git",
    "url":          "https://github.com/GITHUB_USER_NAME/REPOSITORY_FULLNAME.git"
  },
  "scripts": {
    "sync":         "node ../WebModule/run/sync.js; npm update; node ../WebModule/run/page.js",
    "min":          "node ../WebModule/run/minify.js --verbose --strict --keep --pretty",
    "build":        "node ../WebModule/run/minify.js --verbose --strict --keep --module",
    "watch":        "node ../WebModule/run/watch.js --verbose --run hint",
    "page":         "node ../WebModule/run/page.js --verbose",
    "test":         "npm run min; npm run node; npm run browser",
    "node":         "NODE_ENV=production NODE_PATH=lib node --harmony test/node.js",
    "noded":        "NODE_ENV=production NODE_PATH=lib node --debug-brk --harmony test/node.js",
    "browser":      "open http://localhost:8000/REPOSITORY_FULLNAME/test/index.html",
    "sim":          "node ../WebModule/run/sim.js http://localhost:8000/REPOSITORY_FULLNAME/test/index.html",
    "simx":         "node ../WebModule/run/sim.js stop",
    "hint":         "jshint lib/*.js",
    "score":        "node ../WebModule/run/score.js; open lint/plato/index.html",
    "patch":        "node ../WebModule/run/patch.js",
    "setup":        "node ../WebModule/run/setup.js",
    "start":        "cd ../; Python -m SimpleHTTPServer 8000 &",
    "stop":         "killall -- Python -m SimpleHTTPServer 8000; exit 0"
  },
  "webmodule": {
    "develop":      false,
    "label":        ["@dev"],
    "browser": {
      "source":     ["lib/REPOSITORY_NAME.js"],
      "output":     "release/REPOSITORY_NAME.b.min.js"
    },
    "worker": {
      "source":     ["lib/REPOSITORY_NAME.js"],
      "output":     "release/REPOSITORY_NAME.w.min.js"
    },
    "node": {
      "source":     ["lib/REPOSITORY_NAME.js"],
      "output":     "release/REPOSITORY_NAME.n.min.js"
    },
    "nw": {
      "source":     ["lib/REPOSITORY_NAME.js"],
      "output":     "release/REPOSITORY_NAME.nw.min.js"
    }
  },
  "dependencies": {},
  "devDependencies": {},
  "lib":            "./lib/",
  "main":           "./index.js",
  "author":         "GITHUB_USER_NAME",
  "license":        "MIT",
  "contributors":   []
}
```

## Edit package.json

WebModule/run/setup コマンドで作成した package.json は、デフォルトの状態です。  
以下のプロパティを確認し必要に応じて修正してください。

```js
{
  "name":           "uupaa.myexample.js", // npm 名です。変更不要です
  "version":        "0.0.0",              // MyExample.js のバージョン番号です
  "description":    "...",                // モジュールの特徴を簡潔に説明する文言です
                                          // GitHubで設定した文字列がそのまま設定されています
  "keywords":       [..., "WebModule"],   // npm search コマンドで検索するタグを指定します
  "webmodule": {                          // モジュールのビルドに必要な情報です。後ほど詳しく説明します
    ...
  },
  "author":         "...",                // ユーザ名やメールアドレスを設定してください
  "license":        "MIT"                 // 適切なライセンスに変更してください
}
```

## Edit build settings

必要に応じて、package.json の `webmodule` を修正し、ビルドに必要な情報を追加します。

webmodule.browser, worker, node はビルドターゲットの指定です。
これらを省略した場合は、そのモジュールはその環境では動作しないという宣言になります。


```js
{
  "webmodule": {
    "develop": false,
    "labels":  ["@dev", "@xbrowser"],         // ビルド対象のファイル内で使用している @label を列挙します
    "browser": {                              // モジュールがブラウザ上で動作する場合はこのプロパティが必要です
      "source": ["lib/MyExample.js"],         // ビルド対象のファイルを指定します
      "output": "release/MyExample.b.min.js", // ビルド結果の出力先を指定します
    },
    "worker": {                               // モジュールがWebWorkers上で動作する場合はこのプロパティが必要です
      "source": ["lib/MyExample.js"],         // ビルド対象のファイルを指定します
      "output": "release/MyExample.w.min.js", // ビルド結果の出力先を指定します
    },
    "node": {                                 // モジュールがNode.js上で動作する場合はこのプロパティが必要です
      "source": ["lib/MyExample.js"],         // ビルド対象のファイルを指定します
      "output": "release/MyExample.n.min.js", // ビルド結果の出力先を指定します
    },
    "nw": {                                 // モジュールがnode-webkit上で動作する場合はこのプロパティが必要です
      "source": ["lib/MyExample.js"],         // ビルド対象のファイルを指定します
      "output": "release/MyExample.nw.min.js", // ビルド結果の出力先を指定します
    }
  },
  "dependencies": {                           // このモジュールが必要とする(依存している)外部モジュールを指定します
                                              // ここで指定したモジュールは、`npm update` コマンドの実行で
                                              // node_modules ディレクトリ以下にインストールが行われます
                                              // node_modules 以下の外部モジュールは `npm run build` で一緒にビルドが行われます
    "uupaa.thread.js": ""
  },
  "devDependencies": {                        // このモジュールがデバッグ時に必要とする外部モジュールを指定します
                                              // ここに指定したモジュールは `npm run build` で一緒にビルドしません
                                              // あくまでデバッグ用として一時的に使用したい場合に指定します
    "uupaa.xxxxx.js": ""
  }
}
```

- dependencies や devDependencies を編集した場合は忘れずに、`npm update` と `npm run page` コマンドを実行してください
    - `npm update` コマンド実行中にネットワークが切断した場合など、よくわからない状態に陥った場合は、一度 `rm -rf node_modules` を実行し、再度 `npm update` を行ってください。
    - `npm run page` コマンドを実行すると、`test/index.html`, `test/node.js`, `test/worker.js`, `test/nw.js`, `test/package.json` ファイルの再生成が行われます。


## 依存する外部モジュールを dependencies と devDependencies に追加する

dependencies と devDependencies にモジュールを列挙しておくと、`npm run sync` コマンドや `npm update` コマンド実行時に、npm パッケージのダウンロードとインストールが行われます。



