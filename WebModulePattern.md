このエントリでは、Node.js, WebWorkers, Browser のいずれの環境でも動作し、外部ライブラリに依存せず、軽量で見通しの良いモジュールを記述する、新しいモジュール記述のためのコードパターン WebModulePattern を紹介します。

WebModulePattern 及び [WebModule idiom][] は、[WebModule](./WebModule) の一部です。

WebModulePattern は JavaScript において **Write once run anywhere** を実現するための方法の1つです。


# Background

このドキュメントは、モバイル端末の CPU が Many Core 化し、Mobile Web Application が WebWorkers を主体としたマルチスレッド構造にシフトする事を想定して記述しています。  
また、JavaScript の現状に対する理解や、既存のモジュールシステムに対して知識をもち、WebWorkers についても相応の知識を有する **モジュールを作れる側** の方々を想定しています。  
(意味がよくわからない方はこのエントリを読み飛ばしてください)

<!-- 
Webページ作成業務などで AMD 対応が必要となる方々は、このドキュメントが想定している読者ではありません。

AMD非対応については、[AMD をサポートしない理由](WithoutAMD)を参照してください。
-->

WebModulePattern は「コードをシンプルに維持しつつ、次世代の ES6::modules がブラウザに実装されるまでの繋ぎ」と考えています。
CommonJS や AMD も含めて、3〜5年後には不要となっている状況が望ましいと考えています。

[Firefox の ES6 の実装状況をみると](https://developer.mozilla.org/en-US/docs/Web/JavaScript/ECMAScript_6_support_in_Mozilla) ES6::modules の実装も、そう遠くない未来に見えます。

| Module pattern              |                              |
|-----------------------------|------------------------------|
| Browser Module pattern      | `<script src=...>`           |
| [CommonJS][] Module pattern | `require(...)`               |
| [AMD][]                     | `define(...)`                |
| [ES6::modules][]            | `module ...`<br />`export ...`<br />`import ...` |
| [WebModule idiom][]         | `(function(global) {`<br />    ...<br />`})((this ││ 0).self ││ global)` |

WebModule コードパターンは、既に [Codec.js](https://github.com/uupaa/Codec.js) や  [uupaa が公開しているモジュール](https://github.com/uupaa?tab=repositories)で採用されています。


## 様々なプラットフォームで動作するようにモジュール化する

Browser でしか動作しない JavaScript ソースコードを Node.js や WebWorkers, そして node-webkit でも動作するように WebModulePattern で記述しなおしてみましょう。

### ES3スタイルで書かれたレガシーなコード

以下は、ES3当時の古いスタイルで書かれた MyClass.js です。  
MyClass をグローバル空間にエクスポートします。

```js
// Before (変更前のソースコード)
(function(win, undefined) {

function MyClass() {
}

MyClass.prototype.method = function(name) {
    console.log("Hello " + name);
};

win.MyClass = MyClass;

})(window);
```

```html
<script src="MyClass.js"></script>
<script>
new MyClass().method("JavaScriptModule"); // "Hello JavaScriptModule"
</script>
```

## ES3スタイルな古いコードを最新のスタイルにリライト

残念ながら、このような古いスタイルのコードはブラウザ以外の環境では動作しません。  
頑張って全ての行を書き直す必要があります。

ES3スタイルなコードを、以下のように Node.js や WebWorkers でも使えるようにモジュール化していきましょう。

```js
importScripts("MyClass.js");

new MyClass().method("JavaScriptModule"); // "Hello JavaScriptModule"
```

```js
var MyClass = require("./MyClass.js");

new MyClass().method("JavaScriptModule"); // "Hello JavaScriptModule"
```

ES3スタイルな MyClass.js に施す変更は、以下の通りです。

1. 先頭部分に `"use strict"` を追加します

    ```js
    (function(win, undefined) {
    "use strict";
    ```

1. undefined を除去します
    - strict mode では undefined が上書きされる心配はすでにありません
    - 引数を少なく渡す事で undefined を作成するアドホックなコードは既に不要です。strict mode と併用すると「この人の書いたコード大丈夫なのか...?」と疑われる可能性が高まります。全力で回避しましょう

    ```js
    (function(win) {
    "use strict";
    ```

1. ヘッダ(宣言)とボディ(実装)が癒着しないようにコード内にコメントを追加し、ブロックを明確にします
    - [ヘッダとボディを分離する理由](./SplitBody)をご覧ください

    ```js
    (function(win) {
    "use strict";

    // --- dependency modules ----------------------------------
    // --- define / local variables ----------------------------
    // --- class / interfaces ----------------------------------
    function MyClass() {
    }

    // --- implements ------------------------------------------
    MyClass.prototype.method = function(name) {
        console.log("Hello " + name);
    };

    // --- validate / assertions -------------------------------
    // --- exports ---------------------------------------------
    win.MyClass = MyClass;

    })(window);
    ```

1. Node.js でも global オブジェクトが取得できるように `(function(win) { ... })(window);` の部分を書き換えます
    - コードの末尾を [WebModule idiom][] ( (this || 0).self || global )の形に書き換えると、モジュールの内側から global オブジェクトにアクセス可能になりモジュールのエクスポートが簡単になります。

    ```js
    // before

    (function(win) {

        ...

    })(window);
    ```

    ```js
    // after

    (function(global) {

        ...

    })((this || 0).self || global);
    ```

1. `MyClass.prototype.method = function(name) { ... };` と直書きしている function 式を  
    function 文 (`function MyClass_method() { ... }`) の形に直します
    - function 式を function 文に直すことで、メソッドの実体(Body)とAPIの宣言部(Header)を分離できます
        - DevTools のプロファイラを使ったパフォーマンス・チューニングするためにも function 文への変換が必要になります
    - 実装(Body)を implements ブロックに記述し、宣言部分(Header)を class / interfaces ブロックに記述します

    ```js
    // before

    MyClass.prototype.method = function(name) {
        console.log("Hello " + name);
    };
    ```

    ```js
    // after

    // --- class / interfaces ----------------------------------
    MyClass.prototype.method = MyClass_method;

    // --- implements ------------------------------------------
    function MyClass_method(name) {
        console.log("Hello " + name);
    }
    ```

1.  `MyClass["repository"]` を追加します
    - class / interfaces ブロックに、モジュールのリポジトリURL を追加します。
    - `MyClass["repository"]` の値は [Help.js][] から参照されます

    ```js
    // --- class / interfaces ----------------------------------
    function MyClass() {
    }

    //{@dev
    MyClass["repository"] = "https://github.com/GITHUB_USER_NAME/MyClass.js";
    //}@dev
    ```

1.  `function MyClass() { ... }`, `MyClass.prototype.method = MyClass_method;`, `function MyClass_method(name) {...}` に [Help.js][] の [属性](https://github.com/uupaa/Help.js/wiki/AddHelp) を追加します
    - JavaDoc スタイルは使いません。[Help.js][] のオンラインリファレンススタイルを使います
    - `MyClass#method` は `MyClass.prototype.method` を短く省略したものです

    ```js
    // --- class / interfaces ----------------------------------
    function MyClass() {
    }

    //{@dev
    MyClass["repository"] = "https://github.com/GITHUB_USER_NAME/MyClass.js";
    //}@dev

    MyClass.prototype["method"] = MyClass_method; // MyClass#method(name:String):void

    // --- implements -------------------------------------------
    function MyClass_method(name) { // @arg String
                                    // @desc - Module Hello World
        console.log("Hello " + name);
    }
    ```

1. [Valid.js](https://github.com/uupaa/Valid.js/wiki/Valid) を使った $valid や $type などのバリデーションコードを @dev コードブロックの内側に配置します。

    ```js
    // --- implements -------------------------------------------
    function MyClass_method(name) { // @arg String
                                    // @desc - Module Hello World
    //{@dev
        $valud($type(name, "String"), MyClass_method, "name");
    //}@dev

        console.log("Hello " + name);
    }
    ```

    また validate / assertions ブロックに $valid, $type 関数を配置し、必要に応じてコメントを外します。

    ```js
    // --- validate / assertions -------------------------------
    //{@dev
    function $valid(val, fn, hint) { if (global["Valid"]) { global["Valid"](val, fn, hint); } }
    function $type(obj, type) { return global["Valid"] ? global["Valid"].type(obj, type) : true; }
    //function $keys(obj, str) { return global["Valid"] ? global["Valid"].keys(obj, str) : true; }
    //function $some(val, str, ignore) { return global["Valid"] ? global["Valid"].some(val, str, ignore) : true; }
    //function $args(fn, args) { if (global["Valid"]) { global["Valid"].args(fn, args); } }
    //}@dev
    ```

1. プラットフォームを判別する変数を define / local variables ブロックに追加します
    - _runOnNode が true なら Node.js 上で動作しています
    - _runOnWorker が true なら WebWorkers 上で動作しています
    - _runOnBrowser が true なら Browser の Main Thread( UI Thread )上で動作しています
    - _runOnNodeWebKit が true なら node-webkit 上で動作しています

    ```js
    // --- define / local variables ----------------------------
    // var _isNodeOrNodeWebKit = !!global.global;
    // var _runOnNodeWebKit =  _isNodeOrNodeWebKit && /native/.test(setTimeout);
    // var _runOnNode       =  _isNodeOrNodeWebKit && !/native/.test(setTimeout);
    // var _runOnWorker     = !_isNodeOrNodeWebKit && "WorkerLocation" in global;
    // var _runOnBrowser    = !_isNodeOrNodeWebKit && "document" in global;

    // 動作環境確認用
    // console.log({ nw: _runOnNodeWebKit, node: _runOnNode, worker: _runOnWorker, browser: _runOnBrowser });
    ```

1. プラットフォームごとの処理を必要に応じて追加します

    ```js
    // --- implements -------------------------------------------
    function MyClass_method(name) { // @arg String
                                    // @desc - Module Hello World
    //{@dev
        $valid($type(name, "String"), MyClass_method, "name");
    //}@dev

        // ここは必要に応じて
        if (_runOnNode) {
            console.log("Hello " + name + " in Node.js");
        } else if (_runOnWorker) {
            console.log("Hello " + name + " in WebWorkers");
        } else if (_runOnBrowser) {
            console.log("Hello " + name + " in Browser");
        } else if (_runOnNodeWebKit) {
            console.log("Hello " + name + " in node-webkit");
        }
    }
    ```

1. Minifier にリネームされたくない識別子やプロパティを、`object.method` のドットシンタックスから `object["method"]` 形式でアクセスするように書き換えます
    - [Closure Compiler][] の ADVANCED_OPTIMIZATION MODE に対応するために、この作業が必要です
    - モジュールの外部から参照する名前はガードする必要があります

    ```js
    // before

    MyClass.prototype.method = MyClass_method;
    ```

    ```js
    // after

    MyClass["prototype"]["method"] = MyClass_method;
    ```

1. Node.js, node-webkit 用の Common.JS 式のエクスポート処理を export ブロックに追加します

    ```js
    // --- exports ---------------------------------------------
    if (typeof module !== "undefined") {
        module["exports"] = MyClass;
    }
    ```

1. Browser, WebWorkers 用のエクスポート処理を export ブロックにさらに追加します
    - MyClass_ についての説明は [SecondaryModulePattern][] を参照してください。

    ```js
    // --- exports ---------------------------------------------
    if (typeof module !== "undefined") {
        module["exports"] = MyClass;
    }
    global["MyClass" in global ? "MyClass_" : "MyClass"] = MyClass;
    ```

### まとめ

ここまでのコードをまとめると、こうなります。

```js
(function(global) {
"use strict";

// --- dependency modules ----------------------------------
// --- define / local variables ----------------------------
// var _isNodeOrNodeWebKit = !!global.global;
// var _runOnNodeWebKit =  _isNodeOrNodeWebKit && /native/.test(setTimeout);
// var _runOnNode       =  _isNodeOrNodeWebKit && !/native/.test(setTimeout);
// var _runOnWorker     = !_isNodeOrNodeWebKit && "WorkerLocation" in global;
// var _runOnBrowser    = !_isNodeOrNodeWebKit && "document" in global;

// --- class / interfaces ----------------------------------
function MyClass() {
}

//{@dev
MyClass["repository"] = "https://github.com/GITHUB_USER_NAME/MyClass.js";
//}@dev

MyClass["prototype"]["method"] = MyClass_method; // MyClass#method(name:String):void

// --- implements ------------------------------------------
function MyClass_method(name) { // @arg String
                                // @desc - Module Hello World
//{@dev
    $valid($type(name, "String"), MyClass_method, "name");
//}@dev

    // ここは必要に応じて
    if (_runOnNode) {
        console.log("Hello " + name + " in Node.js");
    } else if (_runOnWorker) {
        console.log("Hello " + name + " in WebWorkers");
    } else if (_runOnBrowser) {
        console.log("Hello " + name + " in Browser");
    } else if (_runOnNodeWebKit) {
        console.log("Hello " + name + " in node-webkit");
    }
}

// --- validate / assertions -------------------------------
//{@dev
function $valid(val, fn, hint) { if (global["Valid"]) { global["Valid"](val, fn, hint); } }
function $type(obj, type) { return global["Valid"] ? global["Valid"].type(obj, type) : true; }
//function $keys(obj, str) { return global["Valid"] ? global["Valid"].keys(obj, str) : true; }
//function $some(val, str, ignore) { return global["Valid"] ? global["Valid"].some(val, str, ignore) : true; }
//function $args(fn, args) { if (global["Valid"]) { global["Valid"].args(fn, args); } }
//}@dev

// --- exports ---------------------------------------------
if (typeof module !== "undefined") {
    module["exports"] = MyClass;
}
global["MyClass" in global ? "MyClass_" : "MyClass"] = MyClass;

})((this || 0).self || global);
```

[ES6::modules]: http://wiki.ecmascript.org/doku.php?id=harmony:modules
[SecondaryModulePattern]: ./SecondaryModulePattern
[WebModule idiom]: ./WebModuleIdiom
[CommonJS]: http://wiki.commonjs.org/wiki/CommonJS
[AMD]: http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition
[Closure Compiler]: https://code.google.com/p/closure-compiler/
[Valid.js]: https://github.com/uupaa/Valid.js/wiki/Valid/
[Help.js]: https://github.com/uupaa/Help.js/wiki/Help
