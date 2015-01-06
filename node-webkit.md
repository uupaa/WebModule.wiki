WebModule は version 0.3.0 から node-webkit もサポートしています。

## install node-webkit   

[node-webkit](https://github.com/rogerwang/node-webkit#downloads) の Mac OS 64bit版をダウンロードし適当なディレクトリに展開します(ここでは例として ~/workspace 以下に node-webkit という名前で展開します)。

シェルの設定ファイル(.zshrc など)に、node-webkit のパスの alias を登録しておきます。

```sh
alias nw="~/workspace/node-webkit/node-webkit.app/Contents/MacOS/node-webkit"
```

WebModule のルートディレクトリに移動し、`$ nw test` コマンドを実行すると、node-webkit が起動しテストを実行します。

```sh
$ cd ~/workspace/MyExample.js
$ nw test
```

## Migration

node-webkit のテストが実行されない場合や、WebModule Version 0.1.x, 0.2.x をベースに作成したモジュールは Version 0.3.0 のフォーマットに合わせてところどころを修正する必要があります。  
以下を順番に試してみてください。

1. ~/workspace/WebModule が存在するか確認してください
1. `npm run sync` コマンドを実行してください
    - 何も起きない場合は、`node ../WebModule/run/sync.js` を実行し、再度 `npm run sync` コマンドを実行してください。sync コマンドにより package.json の内容が最新のフォーマットに更新されます
2. `npm run setup` コマンドを実行してください(上書きしますか? の選択肢には全て n を選んでください)。不足しているファイルが補完されます
3. package.json をエディタで開き、webmodule.nw の項目が無ければ追加してください。
    - package.json を更新した場合は、`npm run sync` を実行してください

    ```json
  "webmodule": {
    "develop": false,
    "label": ["@dev"],
    "browser": {
      "source": ["lib/Foo.js"],
      "output": "release/Foo.b.min.js"
    },
    "worker": {
      "source": ["lib/Foo.js"],
      "output": "release/Foo.w.min.js"
    },
    "node": {
      "source": ["lib/Foo.js"],
      "output": "release/Foo.n.min.js"
    },
    "nw": {
      "source": ["lib/Foo.js"],
      "output": "release/Foo.nw.min.js"
    }
  },
    ```

4. lib/{{モジュール名}}.js をエディタで開き、exports ブロックが以下のようになっているか確認してください(ここでは Foo.js を例に説明しています)

    ```js
    // --- exports ---------------------------------------------
    if (typeof module !== "undefined") { // ここが違っていませんか?
        module["exports"] = Foo;
    }
    global["Foo" in global ? "Foo_" : "Foo"] = Foo;
    ```

5. test/testcase.js をエディタで開き、先頭部分が以下のようになっているか確認してください(ここでは Foo.js を例に説明しています)

    ```js
var ModuleTestFoo = (function(global) {

// このコードブロックが違っていませんか?
var _isNodeOrNodeWebKit = !!global.global;
var _runOnNodeWebKit =  _isNodeOrNodeWebKit && /native/.test(setTimeout);
var _runOnNode       =  _isNodeOrNodeWebKit && !/native/.test(setTimeout);
var _runOnWorker     = !_isNodeOrNodeWebKit && "WorkerLocation" in global;
var _runOnBrowser    = !_isNodeOrNodeWebKit && "document" in global;

return new Test("Foo", {
        disable:    false,
        browser:    true,
        worker:     true,
        node:       true,
        nw:         true, // この行が存在しないか、false になっていませんか?
        button:     true,
        both:       true,
    }).add([
        testFoo_value,
        testFoo_isNumber,
        testFoo_isInteger,
    ]).run().clone();
    ```

以上を確認し、それでもよくわからない場合は twitter で @uupaa まで相談してください。