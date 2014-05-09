Node.js, WebWorkers, Browser で動作し、外部ライブラリに依存せず、軽量で見通しの良いモジュールを記述する WebModule コードパターンを紹介します。

WebModule コードパターン 及び [WebModule idiom][] は、[WebModule](https://github.com/uupaa/WebModule/wiki/WebModule) の一部です。

WebModule化は、JavaScript において **Write once run anywhere** を実現するための方法の1つです。

# 背景
このドキュメントは、モバイル端末の CPU が Many Core 化し、Mobile WebApplication が WebWorkers を主体としたマルチスレッド構造にシフトする事を想定して記述しています。  
また、JavaScript の現状に対する理解や、既存のモジュールシステムに対して知識をもち、WebWorkers についても相応の知識を有する **モジュールを作れる側** の方々を想定しています。  
(意味がよくわからない方はこのエントリを読み飛ばしてください)

<!-- 
Webページ作成業務などで AMD 対応が必要となる方々は、このドキュメントが想定している読者ではありません。

AMD非対応については、[AMD をサポートしない理由](WithoutAMD)を参照してください。
-->

WebModule コードパターンは「コードをシンプルに維持しつつ、次世代の ES6::modules がブラウザに実装されるまでの繋ぎ」です。  
WebModule コードパターンも含め、CommonJS、 AMD が、3〜5年後には不要となっている状況が望ましいとも考えています。

[Firefox の ES6 の実装状況をみると](https://developer.mozilla.org/en-US/docs/Web/JavaScript/ECMAScript_6_support_in_Mozilla) ES6::modules の実装も、そう遠くない未来に見えます。

# CommonJS, AMD, WebModule の比較

| idiom              | Module pattern |
|--------------------|-----------------------------|
| `<script src=...>` | Browser Module pattern      |
| `require(...)`       | [CommonJS][] Module pattern |
| `define(...)`        | [Asynchronous Module Definition][] |
| `module ...`<br />`export ...`<br />`import ...` | http://wiki.ecmascript.org/doku.php?id=harmony:modules |
| `(function(global) {`<br />    ...<br />`})((this ││ 0).self ││ global)` | [WebModule idiom][] | 

このドキュメントでは、Node, Worker, Browser のいずれでも動作する新しいモジュールパターン(WebModule コードパターン)を提案します。

WebModule コードパターンは、既に [Task.js](https://github.com/uupaa/Task.js) や  [uupaa が公開しているモジュール](https://github.com/uupaa?tab=repositories)で採用されています。


## 様々なプラットフォームで動作するようにモジュール化する

Browser でしか動作しない JavaScript ソースコードを、Node.js や WebWorkers でも動作するように、 WebModule コードパターンで記述しなおしてみましょう。

以下は、`Class` を定義するコード( Class.js )と、その利用例です。

```js
// (変更前のソースコード)
// @name: Class.js

(function(win) {

function Class() {
}

Class.prototype.method = function(name) {
    console.log("Hello " + name);
};

win.Class = Class;

})(window);
```

```html
<script src="Class.js"></script>
<script>
new Class().method("JavaScriptModule"); // "Hello JavaScriptModule"
</script>
```

これを、以下のように、Node.js や WebWorkers でも使えるようにモジュール化します。

```js
importScripts("Class.js");

new Class().method("JavaScriptModule"); // "Hello JavaScriptModule"
```

```js
var Class = require("./Class.js");

new Class().method("JavaScriptModule"); // "Hello JavaScriptModule"
```

Class.js に施す変更は、以下の通りです。

1. 先頭部分に `"use strict"` を追加します

    ```js
    (function(win) {
    "use strict"
    ```

1. ヘッダ(宣言)とボディ(実装)が癒着しないようにコード内にコメントを追加し、ブロックを明確にします
    - [ヘッダとボディを分離する理由](./SplitBody)をご覧ください

    ```js
    (function(win) {
    // --- variable --------------------------------------------
    // --- define ----------------------------------------------
    // --- interface -------------------------------------------
    function Class() {
    }

    // --- implement -------------------------------------------
    Class.prototype.method = function(name) {
        console.log("Hello " + name);
    };

    // --- export ----------------------------------------------
    win.Class = Class;

    })(window);
    ```

1. Node.js でも global オブジェクトが取得できるように `(function(win) { ... })(window);` の部分を書き換えます
    - コードの末尾を [WebModule idiom][] ( (this || 0).self || global )の形に書き換えると、 モジュールの内側から、global オブジェクトにアクセス可能になり、 モジュールのエクスポートが簡単になります。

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

1. `Class.prototype.method = function(name) { ... };` と直書きしている function 式を  
    function 文 (`function Class_method() { ... }`)に直します
    - function 式を function 文に直すことで、メソッドの実体(Body)と宣言部(Header)を分離できます
        - DevTools のプロファイラを使ったパフォーマンス・チューニングするためにも function 文への変換が必要になります
    - 実装(Body)を implement に記述し、宣言部分(Header)を interface に記述します
    ```js
    // before

    // --- implement -------------------------------------------
    Class.prototype.method = function(name) {
        console.log("Hello " + name);
    };
    ```

    ```js
    // after

    // --- interface -------------------------------------------
    Class.prototype.method = Class_method;

    // --- implement -------------------------------------------
    function Class_method(name) {
        console.log("Hello " + name);
    }
    ```

1.  `Class["repository"]` を追加します
    - interface ブロックに、モジュールのリポジトリURL を追加します
    
    ```js
    // --- interface -------------------------------------------
    function Class() {
    }

    Class["repository"] = "https://github.com/GITHUB_USER_NAME/Class.js";
    ```

1.  `function Class() { ... }`, `Class.prototype.method = Class_method;`, `function Class_method(name) {...}` に [Help.js](https://github.com/uupaa/Help.js/wiki/Help) の [属性](https://github.com/uupaa/Help.js/wiki/AddHelp) を追加します
    - JavaDoc スタイルは使いません。Help.js のオンラインリファレンススタイルを使います
    - `Class#method` は `Class.prototype.method` の省略形です

    ```js
    // --- interface -------------------------------------------
    function Class() { // @help: Class
    }

    Class["repository"] = "https://github.com/GITHUB_USER_NAME/Class.js";

    Class.prototype["method"] = Class_method; // Class#method(name:String):void

    // --- implement -------------------------------------------
    function Class_method(name) { // @arg String:
                                  // @help: Class#method
                                  // @desc: Module Hello World
        console.log("Hello " + name);
    }
    ```

1. [ValidationPattern][] に沿って、 @assert コードブロックと _if 関数を追加します

    ```js
    // --- implement -------------------------------------------
    function Class_method(name) { // @arg String:
                                  // @help: Class#method
                                  // @desc: Module Hello World
    //{@assert
        _if(!Valid.type(name, "String"), Class_method, "name");
    //}@assert

        console.log("Hello " + name);
    }
    ```

    ```js
    //{@assert
    function _if(value, fn, hint) {
        if (value) {
            var msg = fn.name + " " + hint;

            console.error(Valid.stack(msg));
            if (global["Help"]) {
                global["Help"](fn, hint);
            }
            throw new Error(msg);
        }
    }
    //}@assert
    ```


1. プラットフォームを判別する変数を variable ブロックに追加します
    - _inNode が true なら Node.js 上で動作しています
    - _inWorker が true なら WebWorkers 上で動作しています
    - _inBrowser が true なら Browser の Main Thread( UI Thread )上で動作しています

    ```js
    // --- variable --------------------------------------------
    var _inNode = "process" in global;
    var _inWorker = "WorkerLocation" in global;
    var _inBrowser = "document" in global;
    ```

1. プラットフォームごとの処理を必要に応じて追加します

    ```js
    // --- implement -------------------------------------------
    function Class_method(name) { // @arg String:
                                  // @help: Class#method
                                  // @desc: Module Hello World
    //{@assert
        _if(!Valid.type(name, "String"), Class_method, "name");
    //}@assert

        // ここは必要に応じて
        if (_inNode) {
            console.log("(Node.js) Hello " + name);
        } else if (_inWorker) {
            console.log("(WebWorkers) Hello " + name);
        } else if (_inBrowser) {
            console.log("(Browser) Hello " + name);
        }
    }
    ```

1. Minifier にリネームされたくない識別子やプロパティを、ドットシンタックス`["文字列"]` でアクセスするように書き換えます
    - [Closure Compiler][] の ADVANCED_OPTIMIZATION MODE に対応するためには必須です
    - モジュールの外部から参照する名前はガードする必要があります
    ```js
    // before

    Class.prototype.method = Class_method;
    ```

    ```js
    // after

    Class["prototype"]["method"] = Class_method;
    ```

1. Node.js 用のエクスポート処理を export ブロックに追加します

    ```js
    // --- export ----------------------------------------------
    if (_inNode) {
        module["exports"] = Class;
    }
    ```

1. Browser, WebWorkers 用のエクスポート処理を export ブロックに追加します
    - Class_ についての説明は [SecondaryModulePattern][] を参照してください。

    ```js
    // --- export ----------------------------------------------
    if (_inNode) {
        module["exports"] = Class;
    }
    if (global["Class"]) {
        global["Class_"] = Class; // secondary
    } else {
        global["Class"]  = Class; // primary
    }
    ```

### まとめ

ここまでのコードをまとめると、こうなります。

```js
// @name: Class.js

(function(global) {
"use strict";

// --- variable --------------------------------------------
var _inNode = "process" in global;
var _inWorker = "WorkerLocation" in global;
var _inBrowser = "document" in global;

// --- define ----------------------------------------------
// --- interface -------------------------------------------
function Class() { // @help: Class
}
Class["repository"] = "https://github.com/GITHUB_USER_NAME/Class.js";

Class["prototype"]["method"] = Class_method; // Class#method(name:String):void

// --- implement -------------------------------------------
function Class_method(name) { // @arg String:
                              // @help: Class#method
                              // @desc: Module Hello World
//{@assert
    _if(!Valid.type(name, "String"), Class_method, "name");
//}@asseer

    if (_inNode) {
        console.log("(Node.js) Hello " + name);
    } else if (_inWorker) {
        console.log("(WebWorkers) Hello " + name);
    } else if (_inBrowser) {
        console.log("(Browser) Hello " + name);
    }
}

//{@assert
function _if(value, fn, hint) {
    if (value) {
        var msg = fn.name + " " + hint;

        console.error(Valid.stack(msg));
        if (global["Help"]) {
            global["Help"](fn, hint);
        }
        throw new Error(msg);
    }
}
//}@assert

// --- export ----------------------------------------------
if (_inNode) {
    module["exports"] = Class;
}
if (global["Class"]) {
    global["Class_"] = Class; // secondary
} else {
    global["Class"]  = Class; // primary
}

})((this || 0).self || global);
```




[ValidationPattern]: ./ValidationPattern
[SecondaryModulePattern]: ./SecondaryModulePattern
[WebModule idiom]: ./WebModuleIdiom
[CommonJS]: http://wiki.commonjs.org/wiki/CommonJS
[AMD]: http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition
[Asynchronous Module Definition]: http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition
[Closure Compiler]: https://code.google.com/p/closure-compiler/
[Valid.js]: https://github.com/uupaa/Valid.js/wiki/Valid/