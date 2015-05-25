このページは旧バージョンの内容に基づいています。近日中にリライトを行います。2015-05-26 uupaa

------


WebModule idiom は、どこでも動くJavaScriptコードを記述するためのイディオム(トリックの一種)です。  
WebModule idiom を使うと、各プラットフォームにおけるルートオブジェクト(global object)を獲得する事ができます。 

## WebModule idiom version 2
 
2014〜2015年は version 2 のスタイルが使われています。

```js
// WebModule idiom version 2
(function(global) {
"use strict";

// global["MyModule"].say("hello");

})((this || 0).self || global);
```

WebModule idiom version 2 は各プラットフォームにおいて以下のように評価されます。

| platform                              | expression and result |
|---------------------------------------|-----------------------|
| old Node.js                           | `((undefined ││ 0).self ││ global)`<br />→ `((0).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| new Node.js<br />NW.js (Node context) | `((global ││ 0).self ││ global)`<br />→ `((global).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| WebWorkers                            | `((WorkerGlobalScope ││ 0).self ││ undefined)`<br />→ `((WorkerGlobalScope).self)`<br />→ `(WorkerGlobalScope.self)`<br />→ Global Object |
| Browser<br />NW.js (Browser context)  | `((window ││ 0).self ││ undefined)`<br />→ `((window).self)`<br />→ `(window.self)`<br />→ Global Object |

## WebModule idiom version 1
以下は、2013年に使用されていた古い書き方(version 1)です。

```js
// WebModule idiom version 1
(function(global) {
"use strict";

// global["MyModule"].say("hello");

})(this.self || global);
```

## ES6 Modules
ES6 Module スコープ内はデフォルトで strict モードになります。  
また strict モードにおいて this は undefined になるため、WebModule idiom version 2 の `((this ││ 0).self ││ global)` が[エラーになる環境](https://babeljs.io/repl/#?experimental=true&evaluate=true&loose=false&spec=false&code=(function(global)%20%7B%0A%22use%20strict%22%3B%0A%0A%0A%7D)((this%20%7C%7C%200).self%20%7C%7C%20global)%3B)も存在します。

```js
(function(global) {
"use strict";


})((this || 0).self || global); // -> Error "global" is not defined.
```

そのような場合は `var global = global || self;` を使うと[問題を解決可能](https://babeljs.io/repl/#?experimental=true&evaluate=true&loose=false&spec=false&code=var%20global%20%3D%20global%20%7C%7C%20self%3B%0A%0A(function(global)%20%7B%0A%22use%20strict%22%3B%0A%0A%0A%7D)(global)%3B%0A)な場合があります。

```js
var global = global || self;

(function(global) {
"use strict";


})(global);
```


