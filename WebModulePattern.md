このエントリでは、WebModule に使われている 実装パターン(WebModulePattern) について紹介しています。

WebModulePattern は、どこでも動作し軽量で見通しの良いモジュールを記述するためのコードパターンです。  

```js
// WebModulePattern
(function moduleExporter(moduleName, moduleClosure) { // http://git.io/WebModule
"use strict";

return GLOBAL["WebModule"] ? GLOBAL["WebModule"]["exports"](name, closure)
                           : closure(GLOBAL);

})("MyExample", function moduleClosure(global) {

function MyExample() { ... }

return entity;

});
```

## 短縮バージョン

上記の moduleExporter と moduleClosure はさらに短縮し、1行で記述可能です。

```js
GLOBAL["WebModule"]["exports"]("MyExample", function(global) {
"use strict";

function MyExample() { ... }

return entity;

});
```

## GLOBAL

`GLOBAL` や `GLOBAL.WebModule.exports` 関数は別ファイル([WebModule.js](https://github.com/uupaa/WebModule/blob/master/BASE_MODEL/lib/WebModule.js#L23))に記述し、MyExample.js より先にロードしておきます。

```js
// --- global variables ------------------------------------
var GLOBAL = GLOBAL || (this || 0).self || global;

 :

GLOBAL.WebModule = {
    exports: function(name, closure) {
        var alias = name in GLOBAL ? (name + "_") : name;
        var entity = alias in this ? this[alias]
                                   : this[alias] = closure(GLOBAL);

        if (typeof exports !== "undefined") {
            module["exports"] = entity;
        }
        return entity;
    }
};
```

[古いスタイルで書かれたコードを WebModulePattern に書き直す方法](./RewriteToWebModulePattern) についても参照してください。

