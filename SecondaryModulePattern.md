### Secondary Module Pattern

global["Class"] が定義済みの場合に、global["Class"] を上書きせず global["Class_"] を定義するパターンを、  
Secondary Module Pattern と呼んでいます。

このとき、global["Class"] をプライマリーモジュールとよび、global["Class_"] をセカンダリーモジュールと呼びます。

Secondary Module Pattern には2つの用法があります

1. 同じモジュールを多重に読み込んでも、既に読み込まれ動作しているモジュールに影響が出ないようにする
2. Minify していないオリジナルのソースコードと、Minify済みのコードを同一の環境でテスト可能にする
    - プライマリーモジュール と セカンダリーモジュール を切り替えます

```js
// --- export ----------------------------------------------
//{@node
if (_inNode) {
    module["exports"] = Class;
}
//}@node
if (global["Class"]) {
    global["Class_"] = Class; // secondary
} else {
    global["Class"]  = Class; // primary
}
```
