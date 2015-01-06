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
    - `[A]` 先に読み込んだモジュールは global["MyWebModule"] = MyWebModule; としてロードされます
    - `[B]` 後から同じモジュールをロードした場合は、別の名前空間 global["MyWebModule_"] = MyWebModule; としてロードされ、先にロードしたモジュールの動作を阻害しません
    ```html
    <script src="lib/MyWebModule.js">  <!-- [A] -->
    <script src="lib/MyWebModule.js">  <!-- [B] -->
    ```

2. Minifyしていないコードと、Minify後のコードの名前空間を意図的に分けることで、一度のテストで両方のモジュールをテストできます
    - `[C]` 名前空間 global["MyWebModule"] に Minify前のモジュールがロードされます
    - `[D]` 名前空間 global["MyWebModule_"] に Minify後のモジュールがロードされます
    ```html
    <script src="lib/MyWebModule.js">          <!-- [C] -->
    <script src="release/MyWebModule.min.js">  <!-- [D] -->
    ```