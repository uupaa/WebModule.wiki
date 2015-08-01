このエントリでは、WebModule に使われている 実装パターン(WebModulePattern) について紹介しています。

WebModulePattern は、どこでも動作し見通しの良いモジュールを記述するためのコードパターンです。
以下のように記述すると、Browser, Node.js, Worker, NW.js で動作するモジュールを構築できます。

## Namespace

WebModule における `GLOBAL` とは JavaScript のルート要素(window や self, global)を示す定数です。この値は [WebModuleIdiom](./WebModuleIdiom) を使って導き出されます。

WebModulePattern を使って定義したモジュールは GLOBAL 直下ではなく、GLOBAL.WebModule 名前空間の下に export されます。  

## パターン

以下は、モジュールを定義する部分のコードを抜粋したものです。  
`function MyExample() { ... }` が `GLOBAL.WebModule.MyExample` として export されます。  

```js
(function moduleExporter(name, closure) {
    "use strict";

    var entity = GLOBAL["WebModule"]["exports"](name, closure);

    // Node.js 用に export
    if (typeof module !== "undefined") {
        module["exports"] = entity;
    }

    // entity の 初期化処理
    //

    return entity;

})("MyExample", function moduleClosure(global) {
    "use strict";

    function MyExample() { ... }

    return MyExample; // return entity
});
```

## 共通コード

[`GLOBAL` を導き出すコード](./WebModuleIdiom) や `GLOBAL.WebModule.exports` 関数などの共通コードは、別ファイル([WebModule.js](https://github.com/uupaa/WebModule/blob/master/BASE_MODEL/lib/WebModule.js#L23))に記述し、MyExample.js より先にロードしておきます。

[WebModule.js](https://github.com/uupaa/WebModule/wiki/WebModule.js) を参照してください。

また、[古いスタイルで書かれたコードを WebModulePattern に書き直す方法](./RewriteToWebModulePattern) についても参照してください。

## ES6::Modules への対応

TBD: このセクションは推敲や検証が終わっていません。

WebModulePattern で書かれたコードを ES6::Modules の export に対応させるには先頭に1行追加します。  

```js
export       // この行を追加
(function moduleExporter(name, closure) {
    "use strict";

    :

    return entity;

})("MyExample", function moduleClosure(global) {

    function MyExample() { ... }

    return MyExample; // return entity
});
```