## WebModule idiom

```js
// WebModule idiom
(function(global) {

})((this || 0).self || global);
```

WebModule idiom( `(this || 0).self || global` ) は各プラットフォームで以下のように評価されます。

| pattern                     | expression and result |
|-----------------------------|-----------------------|
| A: this=self=undefined         | `((undefined ││ 0).self ││ global)`<br />→ `((0).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| B: this=global, self=undefined | `((global ││ 0).self ││ global)`<br />→ `((global).self ││ global)`<br />→ `((undefined ││ global)`<br />→ `(global)`<br />→ Global Object  |
| C: this=self=WorkerGlobalScope | `((WorkerGlobalScope ││ 0).self ││ undefined)`<br />→ `((WorkerGlobalScope).self)`<br />→ `(WorkerGlobalScope.self)`<br />→ Global Object |
| D: this=self=window            | `((window ││ 0).self ││ undefined)`<br />→ `((window).self)`<br />→ `(window.self)`<br />→ Global Object |

- A は 古い Node.js です
- B は Node.js や node-webkit の Node Context での動作です
- C は WebWorker です
- D は Browser や node-webkit の Browser Context での動作です

このイディオムにより、上記のどのような環境においても Global Object (Top Level Object) を取得することができます。

