### Secondary Module Pattern

global["MyWebModule"] が定義済みの場合に、global["MyWebModule"] を上書きせず global["MyWebModule_"] を定義するパターンを、  
Secondary Module Pattern と呼んでいます。

このとき、global["MyWebModule"] をプライマリーモジュールとよび、global["MyWebModule_"] をセカンダリーモジュールと呼びます。

Secondary Module Pattern には2つの用法があります

1. 同じモジュールを多重に読み込んでも、既に読み込まれ動作しているモジュールに影響が出ないようにする
2. Minify していないオリジナルのソースコードと、Minify済みのコードを同一の環境でテスト可能にする
    - プライマリーモジュール と セカンダリーモジュール を切り替えます

```js
(function(global) {

// --- class / interfaces ----------------------------------
function MyWebModule() {
}

// --- export ----------------------------------------------
if ("process" in global) {
    module["exports"] = MyWebModule;
}
global["MyWebModule" in global ? "MyWebModule_" : "MyWebModule"] = MyWebModule;

})(WEBMODULE_IDIOM);
```
