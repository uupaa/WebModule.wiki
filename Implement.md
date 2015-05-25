MyExample.js モジュールのコードは、lib/MyExample.js にあります。このファイルに必要な機能を実装していきます。


#### Module has two code blocks

lib/MyExample.js は、`function moduleExporter() { ... }` と `function moduleBody() { ... }` の2つで構成されています。

詳細な説明は [WebModuleIdiom](http://git.io/WebModule) を参照してください。

lib/MyExample.js の`function moduleExporter() { ... }`は、モジュールを global 空間に export し、node で require("MyExample") を出来るようにするための定形的なコードです。  
moduleExporter の内側に手をいれる必要は通常ありません。

```js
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
})("MyExample", function moduleBody(global) {

    :
    :

    return MyExample; // return entity
});
```

`function moduleBody() { ... }` がモジュールの実体部分です。

`function MyExample() { ... }` は `class MyExamle` に相当します。

MyExample は MyExample.prototype.concat メソッドを持つシンプルなモジュールです。

最後から2行目で `return MyExample;` を行い、モジュールの実体(ModuleEntity) を戻しています。


```js
(function moduleExporter(moduleName, moduleBody) { // http://git.io/WebModule


    :
    :

})("MyExample", function moduleBody(global) {

"use strict";

// --- dependency modules ----------------------------------
// --- define / local variables ----------------------------
// --- class / interfaces ----------------------------------
function MyExample(value) { // @arg String = "" - comment
    this._value = value || "";
}

MyExample["repository"] = "https://github.com/uupaa/MyExample.js"; // GitHub repository URL. http://git.io/Help
MyExample["prototype"] = Object.create(MyExample, {
    "constructor":  { "value": MyExample          },  // new MyExample(value:String = ""):MyExample
    "concat":       { "value": MyExample_concat   },  // MyExample#concat(a:String):String
});

// --- implements ------------------------------------------
function MyExample_concat(a) { // @arg String
                                     // @ret String
    return this._value + a;
}

return MyExample; // return entity
});
```
