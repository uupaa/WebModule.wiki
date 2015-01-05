## WebModule idiom

```js
// WebModule idiom
(function(global) {

})((this || 0).self || global);
```

WebModule idiom( `(this || 0).self || global` ) は各プラットフォームで以下のように評価されます。

| プラットフォーム   | 評価             |
|-----------------|-----------------|
| Node.js         | `((undefined ││ 0).self ││ global)`<br />→ `((0).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| Node.js (global.this がある場合) | `((global ││ 0).self ││ global)`<br />→ `((global).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| WebWorkers      | `((WorkerGlobalScope ││ 0).self ││ undefined)`<br />→ `((WorkerGlobalScope).self)`<br />→ `(WorkerGlobalScope.self)`<br />→ Global Object |
| Browser(ES5 strict mode) | `((window ││ 0).self ││ undefined)`<br />→ `((window).self)`<br />→ `(window.self)`<br />→ Global Object |

このイディオムにより、上記のどのような環境においても Global Object (Top Level Object) を取得することができます。
