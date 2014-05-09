Node.js, WebWorkers, Browser で動作し、外部ライブラリに依存せず、軽量で見通しの良いモジュールを記述する WebModule コードパターンを紹介します。

WebModule コードパターン 及び [WebModule idiom](#WebModuleIdiom) は、[WebModule](https://github.com/uupaa/WebModule/wiki/WebModule) の一部です。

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
| `module ...` `export ...` `import ...` | http://wiki.ecmascript.org/doku.php?id=harmony:modules |
| `(function(global) {`<br />    ...<br /> `})((this ││ 0).self ││ global)` | [WebModule idiom][] | 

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

Class.js に施す拡張は、以下の通りです。

1. `"use strict"` を追加します

1. ヘッダ(宣言)とボディ(実装)が癒着しないようにコード内にコメントを追加し、ブロックを明確にします

    ```js
    // --- variable --------------------------------------------
    // --- define ----------------------------------------------
    // --- interface -------------------------------------------
    // --- implement -------------------------------------------
    // --- export ----------------------------------------------
    ```
    - ヘッダとボディを分離するのは、コードの行数が増えた場合にも、コードの先頭部分(ヘッダ部分)を一瞥すれば 60〜80% の情報を得られるようにするためです
        - ヘッダとボディを分離せず、何千〜何万行ものコードがフラットに書かれているライブラリを見たことはありませんか?  
          スコープ(コンテキスト)が大きすぎて、一見するとさっぱり意味が分からないコードに遭遇したことはありませんか? 

        ```js
        // スコープが巨大化する、ダメな実装例
        // このようにしてしまうと、時間とともにファットに、見通しが悪くなっていく
        (function(window, undefined) {
        var Class = {
            method1: function() {
                ...
            },
            ...
            method99: function() {
                ...
            },
            method100: function() {
            }
        };
        window.Class = Class;
        })(window);
        ```

    - API 一覧を把握をしたいだけなのに、ソースコードを最後まで査読するのは時間の無駄です
    - ヘッダとボディを分離する事で、このような無駄を無くす事ができます

1. Node.js でも global オブジェクトが取得できるように `(function(win) { ... })(window);` の部分を書き換えます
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

1. `Class.prototype.method = function(name) { ... };` と直書きしている function 式を function 文に直します
    - 宣言部分を interface に記述し、実装部分を implement に記述します
    - function 文は、DevTools 上でプロファイラを使ったパフォーマンス・チューニングをするためにも必要です
    ```js
    // before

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

1.  `function Class() { ... }`, `Class.prototype.method = Class_method;`, `function Class_method(name) {...}` に [Help.js](https://github.com/uupaa/Help.js/wiki/Help) の [属性](https://github.com/uupaa/Help.js/wiki/AddHelp) を追加します
    - JavaDoc スタイルは使いません。Help.js のオンラインリファレンススタイルを使います
    - `Class#method` は `Class.prototype.method` の省略形です

    ```js
    // --- interface -------------------------------------------
    function Class() { // @help: Class
    }
    Class["name"] = "Class";
    Class["repository"] = "https://github.com/YOUR_NAME/Class.js";

    Class.prototype["method"] = Class_method; // Class#method(name:String):void

    // --- implement -------------------------------------------
    function Class_method(name) { // @arg String:
                                  // @help: Class#method
                                  // @desc: Module Hello World
        console.log("Hello " + name);
    }
    ```

1. プラットフォームを判別する変数を追加します
    - `var _inNode, _inWorker, _inBrowser;`

1. プラットフォームごとの処理を(必要に応じて)追加します
    - `if (_inNode) { }`, `if (_inWorker) { }`, `if (_inBrowser) { }`

1. リネームされたくない識別子やプロパティをドットシンタックスから `["name"]` でアクセスするように書き換えます
    - [Closure Compiler][] の ADVANCED_OPTIMIZATION MODE に対応するために必要です
    - モジュールの外部から参照する名前はガードする必要があります
    ```js
    // before

    Class.prototype.method = Class_method;
    ```

    ```js
    // after

    Class.prototype["method"] = Class_method;
    ```

1. Node.js 用のエクスポート処理を追加します

    ```js
    if (_inNode) {
        module["exports"] = Class;
    }
    ```


### Node.js, Browser, WebWorkers の各環境でグローバルオブジェクトを取得する

global オブジェクトの導出部分を改良しましょう。
コードの末尾を [WebModule idiom][] ( `(this || 0).self || global` )の形に書き換えると、
モジュールの内側から、global オブジェクトにアクセス可能になり、
モジュールのエクスポートが簡単になります。

```js
// 元のコード

(function(win) {

})(window);
```

```js
// 書き換え後のコード

(function(global) {

})((this || 0).self || global);
```

### プラットフォーム判定用の定数を追加する

先ほどの書き換えで、Node.js, Browser, WebWorkers の global オブジェクトが取得可能になりました。  
つぎは、プラットフォームを判別する定数を追加してみましょう。

variable ブロックに3行追加します。

```js

// --- variable --------------------------------------------
var _inNode = "process" in global;
var _inWorker = "WorkerLocation" in global;
var _inBrowser = "document" in global;

```

動作プラットフォームを個別に意識する必要がなければ、これらの変数は省略できます。

### プラットフォームごとの処理を追加する

ここまでの作業で、global オブジェクトの導出と、プラットフォームを判別する定数を追加しました。  
今度は、プラットフォームごとの処理を追加してみましょう。

implement ブロックから export ブロックの間に(必要に応じて)実装を追加していきます。

```js
// プラットフォームごとの処理

if (youNeed) {
    if (_inNode) {
        console.log("run on Node.js");

    } else if (_inWorker) {
        onmessage = function(event) {
            postMessage("run on WebWorkers");
        };

    } else if (_inBrowser) {
        console.log("run on Browser");
    }
}
```

### Node.js 用のエクスポート処理を追加する

いよいよ最後の作業です。  
モジュールをエクスポートしましょう。

export ブロックに以下のコードを追加します。

```js
if (_inNode) {
    module["exports"] = Class;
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
Class["name"] = "Class";
Class["repository"] = "https://github.com/YOUR_NAME/Class.js";

Class.prototype["method"] = Class_method; // Class#method(name:String):void

// --- implement -------------------------------------------
function Class_method(name) { // @arg String:
                              // @help: Class#method
                              // @desc: Module Hello World
    console.log("Hello " + name);
}

// ここは必要に応じて
if (youNeed) {
    if (_inNode) {
        console.log("run on Node.js");

    } else if (_inWorker) {
        onmessage = function(event) {
            postMessage("run on WebWorkers");
        };

    } else if (_inBrowser) {
        console.log("run on Browser");
    }
}

// --- export ----------------------------------------------
if (_inNode) {
    module["exports"] = Class;
}
global["Class"] = Class;

})((this || 0).self || global);
```


### WebModule コードパターン テンプレート

WebModule コードパターンで書かれたコードのテンプレートです。

```js
// @name: Class.js

(function(global) {
"use strict";

// --- variable --------------------------------------------
var _inNode  = "process" in global;
var _inWorker = "WorkerLocation" in global;
var _inBrowser = "document" in global;

// --- define ----------------------------------------------
// --- interface -------------------------------------------
function Class() { // @help: Class
}
Class["name"] = "Class";
Class["repository"] = "https://github.com/GITHUB_USER_NAME/Class.js";

// --- implement -------------------------------------------
if (_inNode) {
} else if (_inWorker) {
} else if (_inBrowser) {
}

// --- export ----------------------------------------------
if (_inNode) {
    module["exports"] = Class;
}
global["Class"] = Class;

})((this || 0).self || global);
```

<a name="WebModuleIdiom">
### WebModule idiom

```js
// WebModule idiom
(function(global) {

})((this || 0).self || global);
```

WebModule idiom( `(this || 0).self || global` ) は各プラットフォームで以下のように評価されます。

| プラットフォーム   | 評価             |
|-----------------|-----------------|
| Node.js         | `((undefined ││ 0).self ││ global)`<br />→ `((0).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| WebWorkers      | `((WorkerGlobalScope ││ 0).self ││ undefined)`<br />→ `((WorkerGlobalScope).self)`<br />→ `(WorkerGlobalScope.self)`<br />→ Global Object |
| Browser(ES5 strict mode) | `((window ││ 0).self ││ undefined)`<br />→ `((window).self)`<br />→ `(window.self)`<br />→ Global Object |

このイディオムにより、どのような環境においても Global Object (Top Level Object) を取得することができます。


## Other Code Pattern 

`$ node WebModule/clone` コマンドで生成される [lib/モジュール名.js]((https://github.com/uupaa/WebModule/blob/master/lib/Zzz.js) にはさらに以下のコードパターンが組み込まれています。

### Validation (Assertion)

`//{@assert ... //}@assert` や [Valid.js][] による、実行時引数の範囲チェックと型チェックが実装されています。

```js
//{@assert
    _if(!Valid.type(変数名, "型1/型2"), 関数名, "コードハイライト");
//}@asseer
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

### Primary and Secondary Module

global["Zzz"] が定義済みの場合に、global["Zzz"] を上書きせず global["Zzz_"] を定義するようになっています。  
このとき、Zzz をプライマリーモジュール, Zzz_ をセカンダリーモジュールと呼びます。

この仕組には２つの意味があります。

1. 同じモジュールを多重に読み込んでも、既に読み込まれ動作しているモジュールの影響がないようにする
2. ソースコードとMinify済みのコードを同一の環境でテスト可能にする(ZzzとZzz_ を切り替えてテスト可能にする)

```js
// --- export ----------------------------------------------
//{@node
if (_inNode) {
    module["exports"] = Zzz;
}
//}@node
if (global["Zzz"]) {
    global["Zzz_"] = Zzz; // secondary
} else {
    global["Zzz"]  = Zzz; // primary
}
```





[WebModule idiom]: #WebModuleIdiom
[CommonJS]: http://wiki.commonjs.org/wiki/CommonJS
[AMD]: http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition
[Asynchronous Module Definition]: http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition
[Closure Compiler]: https://code.google.com/p/closure-compiler/
[Valid.js]: https://github.com/uupaa/Valid.js/wiki/Valid/