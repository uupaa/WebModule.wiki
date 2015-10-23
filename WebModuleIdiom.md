このエントリでは、WebModule に使われている Idiom(トリック) について解説しています。

<hr />

WebModule はどこでも動きます。

この「どこでも動く」JavaScriptを実現するためのイディオムが WebModuleIdiom です。
この idiom を使うと、各プラットフォームにおけるルートオブジェクト(GLOBAL object)を獲得する事ができます。

```
// WebModuleIdiom
var GLOBAL = GLOBAL || (this || 0).self || global;
```

`var GLOBAL = GLOBAL || ... ` で、`GLOBAL` が既に宣言されている場合は、GLOBAL 値を採用します。Electron や Node.js がこのケースです。  
`GLOBAL` が undefined の場合は `(this || 0).self || global` を各プラットフォームの都合に合わせて評価します。

| platform                              | expression and result |
|---------------------------------------|-----------------------|
| Node.js and<br />NW.js (Node context) | `((global ││ 0).self ││ global)`<br />→ `((GLOBAL).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| WebWorkers                            | `((WorkerGlobalScope ││ 0).self ││ undefined)`<br />→ `((WorkerGlobalScope).self)`<br />→ `(WorkerGlobalScope.self)`<br />→ Global Object |
| Browser and<br />NW.js (Browser context)  | `((window ││ 0).self ││ undefined)`<br />→ `((window).self)`<br />→ `(window.self)`<br />→ Global Object |


### WebModuleIdiom with ES6 Modules
ES6 Module スコープ内はデフォルトで strict モードになります。  
また strict モードにおいて this は undefined になるため、WebModule idiom の `((this ││ 0).self ││ global)` が[エラーになる環境](https://babeljs.io/repl/#?experimental=true&evaluate=true&loose=false&spec=false&code=(function(global)%20%7B%0A%22use%20strict%22%3B%0A%0A%0A%7D)((this%20%7C%7C%200).self%20%7C%7C%20global)%3B)も存在します。

```js
var MY_GLOBAL = (this || 0).self || global; // -> Error "global" is not defined.
```

そのような場合は `var GLOBAL = GLOBAL || self;` を使い[問題を解決](https://babeljs.io/repl/#?experimental=true&evaluate=true&loose=false&spec=false&code=var%20GLOBAL%20%3D%20GLOBAL%20%7C%7C%20self%3B%0A%0A(function(global)%20%7B%0A%22use%20strict%22%3B%0A%0A%0A%7D)(GLOBAL)%3B%0A)します。

```js
var GLOBAL = GLOBAL || self;

(function(global) {


})(GLOBAL);
```


