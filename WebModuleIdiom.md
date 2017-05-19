このエントリでは、WebModule に使われている Idiom(トリック) について解説しています。

<hr />

WebModule はどこでも動きます。

この「どこでも動く」JavaScriptを実現するためのイディオムが WebModuleIdiom です。
この idiom を使うと、各プラットフォームにおけるルートオブジェクト(GLOBAL object)を獲得する事ができます。

```js
// WebModuleIdiom
var GLOBAL = (this || 0).self || global;
```

`GLOBAL` が既に宣言されている環境では global の値で GLOBAL を上書きします、electron や Node.js がこのケースです。  
`GLOBAL` が undefined の場合は `(this || 0).self || global` を各プラットフォームの都合に合わせて評価します。

| platform                              | expression and result |
|---------------------------------------|-----------------------|
| Node.js and<br />NW.js (Node context) | this = global, global = global<br>`(global ││ 0).self ││ global`<br />→ `(GLOBAL).self ││ global`<br />→ `undefined ││ global`<br />→ `global`<br />→ Global Object  |
| WebWorkers                            | this = WorkerGlobalScope, global = undefined<br>`(WorkerGlobalScope ││ 0).self ││ undefined`<br />→ `(WorkerGlobalScope).self ││ undefined`<br />→ `WorkerGlobalScope.self  ││ undefined`<br />→ Global Object |
| Browser and<br />NW.js (Browser context)  | this = window, global = undefined<br>`(window ││ 0).self ││ undefined`<br />→ `(window).self ││ undefined`<br />→ `window.self ││ undefined`<br />→ Global Object |


### WebModuleIdiom with ESModules
ESModules スコープ内はデフォルトで strict モードになります。  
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


