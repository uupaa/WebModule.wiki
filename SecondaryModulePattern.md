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

1. 同じモジュールが何度もロードされるような状況に陥った場合でも、後からロードしたモジュールが、先にロードされ既に動作しているモジュールを上書きしてしまい、不正な挙動を起こすようなトラブルを未然に防ぐことができます。
    ```
    <script src="lib/MyWebModule.js">  // 先に読み込んだモジュールは global["MyWebModule"] = MyWebModule; にロードされます
        :
    <script src="lib/MyWebModule.js">  // 後から同じモジュールをロードした場合は、別の名前空間 global["MyWebModule_"] = MyWebModule; にロードされ、先にロードしたモジュールの動作を阻害しません
    ```

2. 生のコードと、Minify後のコードの名前空間を分けることで、一度に両方をテストできます
    ```
    <script src="lib/MyWebModule.js">  // 名前空間 global["MyWebModule"] にモジュールがロードされます
        :
    <script src="release/MyWebModule.min.js">  // 名前空間  global["MyWebModule_"] にモジュールがロードされます
    ```
