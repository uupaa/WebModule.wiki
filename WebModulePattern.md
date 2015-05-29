このエントリでは、WebModule に使われている 実装パターン について解説しています。

<hr />

WebModulePattern は、Browser, WebWorkers, Node.js, node-webkit のいずれの環境でも動作し、軽量で見通しの良いモジュールを記述する、新しいモジュール記述のためのコードパターンです。

WebModulePattern は JavaScript において **Write once run anywhere** を実現するための方法の1つです。

## ES6::Modules とモジュールパターン
ES6 では `import` `export` 構文が追加され、ES6の構文を使うと見慣れたスタイルでモジュールを記述し利用することが可能になりました。

ただ、残念ながら、モバイルブラウザの[ユースケース](./MobileWebAppModuleLoaderUseCase)と ES6::Modules はあまり上手くマッチしません。
従来のサーバでファイルを結合して送信する方法も引き続き必要とされています。

<hr />

# 様々なプラットフォームで動作するようにモジュール化する

このセクションでは、Browser でしか動作しない ES3 なJavaScript を Node.js や WebWorkers, そして node-webkit でも動作するように WebModulePattern でリライトする過程を説明します。

## ES3スタイルで書かれたレガシーなコード

以下は ES3当時の古いスタイルで書かれた MyExample.js です。  
MyExample をグローバル空間にエクスポートしています。

```js
// Before (変更前のソースコード)
(function(win, undefined) {

function MyExample(value) {
    this._value = value || "";
}

MyExample.prototype.concat = function(a) {
    return this._value + a;
};

win.MyExample = MyExample;

})(window);
```

```html
<script src="MyExample.js"></script>
<script>
new MyExample("Hello").concat("JavaScript"); // "HelloJavaScript"
</script>
```

## スタイルをリライトし新しいコードに

先ほどのES3基準の古いスタイルのコードは、残念ながらブラウザ以外の環境で動作しません。  
頑張って全ての行を書き直す必要があります。

スタイルを新しくしつつ、Node.js や WebWorkers でも動作するようにモジュール化もしましょう。

```js
importScripts("MyExample.js");

new MyExample("Hello").concat("JavaScript"); // "HelloJavaScript"
```

```js
require("./MyExample.js");

new MyExample("Hello").concat("JavaScript"); // "HelloJavaScript"
```

ES3スタイルな MyExample.js に施す変更は以下の通りです。

1. 先頭部分に `"use strict"` を追加します

    ```js
    (function(win, undefined) {
    "use strict";
    ```

1. undefined を除去します
    - ES5 strict mode では undefined は上書きできません
    - 引数を1つ少なく渡す事で undefined を作成するアドホックなコードは lint ツールが普及する前のカビが生えた古いやり方です。削りましょう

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
    function MyExample(value) {
        this._value = value || "";
    }

    // --- implements ------------------------------------------
    MyExample.prototype.concat = function(a) {
        return this._value + a;
    };

    // --- validate and assert functions -----------------------

    })(window);
    ```

1. Node.js でも global オブジェクトが取得できるように `(function(win) { ... })(window);` の部分を書き換えます
    - コードの先頭に `(function moduleExporter(...) { })` を追加します
    - moduleExporter の下に `})("MyExample, function moduleBody(global) {` を追加します
    - ファイルの最後に `return MyExample; }` を追加します

    ```js
    // before

    (function(win) {

        ...

    })(window);
    ```

    ```js
    // after

    (function moduleExporter(moduleName, moduleBody) { // http://git.io/WebModule
       "use strict";

        var alias  = moduleName in GLOBAL ? (moduleName + "_") : moduleName; // switch
        var entity = moduleBody(GLOBAL);

        GLOBAL[alias] = entity;

        if (typeof modules !== "undefined") {
            GLOBAL["modules"]["register"](alias, moduleBody, entity["repository"]);
        }
        if (typeof exports !== "undefined") {
            module["exports"] = entity;
        }
    })("MyExample, function moduleBody(global) {

            :
            :

        return MyExample; // return entity
    });
   ```

1. `MyExample.prototype.concat = function(a) { ... };` と直書きしている function 式を  
    function 文 (`function MyExample_concat(a) { ... }`) の形に直します
    - function 式を function 文に直すことで、メソッドの実体(Body)とAPIの宣言部(Header)を分離できます
        - DevTools のプロファイラを使ったパフォーマンス・チューニングするためにも function 文への変換が必要になります
    - 実装(Body)を implements ブロックに記述し、宣言部分(Header)を class / interfaces ブロックに記述します
    - Object.create を伴った宣言を行い、将来 getter や setter も定義できるようにしておきます

    ```js
    // before

    MyExample.prototype.concat = function(a) {
        return this._value + a;
    };
    ```

    ```js
    // after

    // --- class / interfaces ----------------------------------
    MyExample.prototype = Object.create(MyExample, {
        constructor:    { value: MyExample              },
        concat:         { value: MyExample_concat,      },
    });

    // --- implements ------------------------------------------
    function MyExample_concat(a) {
        return this._value + a;
    }
    ```

1.  `MyExample.repository` を追加します
    - class / interfaces ブロックに、モジュールのリポジトリURL を追加します。
    - `MyExample.repository` の値は `MyExample.help`, `Help("MyExample")` 実行時に使用します

    ```js
    // --- class / interfaces ----------------------------------
    function MyExample(...) {
        ...
    }

    MyExample.repository = "https://github.com/{GitHubユーザ名}/MyExample.js";
    MyExample.prototype = Object.create(MyExample, {
        ...
    });
    ```

1.  MyExample のコンストラクタや concatメソッドに [Function Attribute](./Validate#function-attribute) を追加します
    - JavaDoc(JsDoc) スタイルは使いません。オンラインリファレンススタイルを使います
        - [Validate](./Validate) を参照してください
    - `MyExample#concat` は `MyExample.prototype.concat` を省略したものです

    ```js
    // --- class / interfaces ----------------------------------
    function MyExample(value) { // @arg String = ""
        this._value = value || "";
    }

    MyExample.repository = "https://github.com/{GitHubユーザ名}/MyExample.js";
    MyExample.prototype = Object.create(MyExample, {
        constructor:    { value: MyExample              }, // new MyExample(value:String = ""):MyExample
        concat:         { value: MyExample_concat,      }, // MyExample#concat(a:String):String
    });

    // --- implements -------------------------------------------
    function MyExample_concat(a) { // @arg String
                                   // @ret String
        return this._value + a;
    }
    ```

1. [`$valid`](./Validate#valid) や [`$type`](./Validate#type) などのバリデーションコードを @dev コードブロックの内側に配置します。

    ```js
    function MyExample(value) { // @arg String = ""
    //{@dev
        $valid($type(value, "String|omit"), MyExample, "value");
    //}@dev

        this._value = value || "";
    }

    // --- implements -------------------------------------------
    function MyExample_concat(a) { // @arg String
                                   // @ret String
    //{@dev
        $valud($type(a, "String"), MyExample_concat, "a");
    //}@dev

        return this._value + a;
    }
    ```

    また validate and assert functions ブロックに [バリデート関数](./Validate) を配置し、必要に応じてコメントを外します。

    ```js
    // --- validate and assert functions -----------------------
    //{@dev https://github.com/uupaa/WebModule/wiki/Validate
    //function $type(value, types)                  { return GLOBAL["Valid"] ? GLOBAL["Valid"].type(value, types) : true; }
    //function $keys(value, keys)                   { return GLOBAL["Valid"] ? GLOBAL["Valid"].keys(value, keys)  : true; }
    //function $some(value, candidate, ignoreCase)  { return GLOBAL["Valid"] ? GLOBAL["Valid"].some(value, candidate, ignoreCase) : true; }
    //function $args(api, args)                     { if (GLOBAL["Valid"]) { GLOBAL["Valid"].args(api, args); } }
    //function $valid(value, api, highlihgt)        { if (GLOBAL["Valid"]) { GLOBAL["Valid"](value, api, highlihgt); } }
    //}@dev
    ```

1. Minifier にリネームされたくない識別子やプロパティを `object.concat` のドットシンタックス形式から `object["concat"]` のブラケット形式に書き換えます
    - [Closure Compiler](https://code.google.com/p/closure-compiler/) の ADVANCED_OPTIMIZATION MODE に対応するためには、この作業が必要です
    - モジュールの外部から参照する名前はリネームされないようにガードが必要です

    ```js
    // before

    MyExample.prototype.concat = MyExample_concat;
    ```

    ```js
    // after

    MyExample["repository"] = "https://github.com/{GitHubユーザ名}/MyExample.js";
    MyExample["prototype"] = Object.create(MyExample, {
        "constructor":  { "value": MyExample            },
        "concat":       { "value": MyExample_concat,    },
    });
    ```


### まとめ

ここまでのコードをまとめると、こうなります。

```js
(function moduleExporter(moduleName, moduleBody) { // http://git.io/WebModule
   "use strict";

    var alias  = moduleName in GLOBAL ? (moduleName + "_") : moduleName; // switch module. http://git.io/Minify
    var entity = moduleBody();

    if (typeof modules !== "undefined") {
        GLOBAL["modules"]["register"](alias, moduleBody, entity["repository"]);
    }
    if (typeof exports !== "undefined") {
        module["exports"] = entity;
    }
    GLOBAL[alias] = entity;

})("MyExample", function moduleBody() {

"use strict";

// --- dependency modules (optional) -----------------------
// --- define / local variables (optional) -----------------
// --- class / interfaces ----------------------------------
function MyExample(value) { // @arg String = "" - comment

//{@dev
  //$valid($type(value, "String|omit"), MyExample, "value");
//}@dev

    this._value = value || "";
}

MyExample["repository"] = "https://github.com/uupaa/MyExample.js";
MyExample["prototype"] = Object.create(MyExample, {
    "constructor":  { "value": MyExample          },  // new MyExample(value:String = ""):MyExample
    "concat":       { "value": MyExample_concat   },  // MyExample#concat(a:String):String
});

// --- implements ------------------------------------------
function MyExample_concat(a) { // @arg String
                               // @ret String
//{@dev
    $valud($type(a, "String"), MyExample_concat, "a");
//}@dev

    return this._value + a;
}

// --- validate and assert functions -----------------------
//{@dev https://github.com/uupaa/WebModule/wiki/Validate
//function $type(value, types)                  { return GLOBAL["Valid"] ? GLOBAL["Valid"].type(value, types) : true; }
//function $keys(value, keys)                   { return GLOBAL["Valid"] ? GLOBAL["Valid"].keys(value, keys)  : true; }
//function $some(value, candidate, ignoreCase)  { return GLOBAL["Valid"] ? GLOBAL["Valid"].some(value, candidate, ignoreCase) : true; }
//function $args(api, args)                     { if (GLOBAL["Valid"]) { GLOBAL["Valid"].args(api, args); } }
//function $valid(value, api, highlihgt)        { if (GLOBAL["Valid"]) { GLOBAL["Valid"](value, api, highlihgt); } }
//}@dev

return MyExample; // return ModuleEntity

});
```

このままだと GLOBAL 変数が未定義になってしまうため、次の一行を追加します。

`var GLOBAL = GLOBAL || (this || 0).self || global;`

または、[WebModuleGlobal.js](https://github.com/uupaa/WebModule/blob/master/lib/WebModuleGlobal.js) のようなグローバル変数を提供するソースコードを先に読み込む事で解決してください。
