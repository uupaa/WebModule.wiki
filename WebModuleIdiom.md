このエントリでは、WebModule に使われている Idiom(トリック) について解説しています。

<hr />

WebModule はどこでも動きます。

この「どこでも動く」JavaScriptを実現するためのイディオムが WebModuleIdiom です。
この idiom を使うと、各プラットフォームにおけるルートオブジェクト(GLOBAL object)を獲得する事ができます。

```js
// WebModuleIdiom
// var GLOBAL = (this || 0).self || global; // version 0.7.3

var GLOBAL = (this || 0).self || (typeof self !== "undefined") ? self : global; // support ESModules
```

`GLOBAL` が既に宣言されている環境では global の値で GLOBAL を上書きします、electron や Node.js がこのケースです。  
`GLOBAL` が undefined の場合は WebModuleIdiom を各プラットフォームの都合に合わせて評価し、Global Object を獲得します。

| platform          | this | self | global | expression and result |
|-------------------|------|------|--------|-----------------------|
| Browser           | :o:  | :o:  |        | `(window ││ 0).self ││ (true) ? self : undefined`<br />→ `(window).self`<br />→ `window.self`<br />→ Window Object |
| ESModules         |      | :o:  |        | `(undefined ││ 0).self ││ (true) ? self : undefined`<br />→ `(0).self ││ self`<br />→ `undefined ││ self`<br />→ Window Object |
| Worker            | :o:  | :o:  |        | `(WorkerGlobalScope ││ 0).self ││ (true) ? self : undefined`<br />→ `(WorkerGlobalScope).self`<br />→ `WorkerGlobalScope.self`<br />→ WorkerGlobalScope Object |
| Node.js           | :o:  |      | :o:    | `(global ││ 0).self ││ (false) ? undefined : global`<br />→ `(GLOBAL).self ││ global`<br />→ `undefined ││ global`<br />→ `global`<br />→ Global Object |
| Electron<br>main<br>context   | :o:  | :o:  | :o:    | `(global ││ 0).self ││ (true) ? self : global`<br />→ `(GLOBAL).self ││ self`<br />→ `undefined ││ self`<br />→ `global`<br />→ Global Object |
| Electron<br>render<br>context | :o:  | :o:  |        | `(window ││ 0).self ││ (true) ? self : undefined`<br />→ `(window).self`<br />→ `window.self`<br />→ Window Object |
| NW.js<br>node<br>context      | :o:  | :o:  | :o:    | `(global ││ 0).self ││ (true) ? self : global`<br />→ `(GLOBAL).self ││ self`<br />→ `undefined ││ self`<br />→ `global`<br />→ Global Object |
| NW.js<br>browser<br>context   | :o:  | :o:  |        | `(window ││ 0).self ││ (true) ? self : undefined`<br />→ `(window).self`<br />→ `window.self`<br />→ Window Object |


