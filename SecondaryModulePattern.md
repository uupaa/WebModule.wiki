```js
(function(global) {

// --- class / interfaces ----------------------------------
function MyWebModule() {
}

// --- export ----------------------------------------------
global["MyWebModule" in global ? "MyWebModule_"
                               : "MyWebModule"] = MyWebModule;

})(WEBMODULE_IDIOM);
```

上記のコードの `global["MyWebModule" in global ...] = MyWebModule;` のように、  
global["MyWebModule"] が定義済みの場合に global["MyWebModule_"] を定義するパターンを Secondary Module Pattern と呼んでいます。

このパターンには、以下の使いどころがあります。

1. 同じモジュールを多重に読み込んだ場合でも、最初に読み込まれた MyWebModule の上書きを回避できる
    ```
    <script src="lib/MyWebModule.js"></script>  // global["MyWebModule"] = MyWebModule; が実行される
        :
    <script src="lib/MyWebModule.js"></script>  // global["MyWebModule_"] = MyWebModule; が実行される
    ```

2. Minify していないオリジナルのソースコードと、Minify済みのコードを同一の環境でテスト可能にする
    ```
    <script src="lib/MyWebModule.js"></script>  // global["MyWebModule"] = MyWebModule; が実行される
        :
    <script src="release/MyWebModule.min.js"></script>  // global["MyWebModule_"] = MyWebModule; が実行される
    ```
