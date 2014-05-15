WebModuleCodePattern change history

## 2014-05-15

1. ソースコードの先頭から @name, @require, @cutoff を除去し、  
    package.json x-build に labels: ["@dev"] を追加

    ```js
    - // @name: Zzz.js
    - // @require: Valid.js
    - // @cutoff: @assert @node
    ```

    ```js
    "x-build": {
        "labels": ["@dev"]
    },
    ```

2. dependency module ブロックを追加。Help と Valid に説明を追加  
   package.json の x-build.module.develop に "uupaa.help.js" を追加

    ```js
    + // --- dependency module -----------------------------------
    + //{@dev
    + var Help  = global["Help"]  || require("uupaa.help.js");  // http://git.io/Help
    + var Valid = global["Valid"] || require("uupaa.valid.js"); // http://git.io/Valid
    + //}@dev
    ```

    ```js
    + "x-build": {
    +   "module": {
    +     "develop": ["uupaa.help.js", "uupaa.valid.js"],
    +   }
    + }
    ```

3. variable ブロックを local variable に変更

    ```js
    - // --- variable --------------------------------------------
    + // --- local variable --------------------------------------
    ```

4. 全ての @assert ブロックを @dev に変更し、Minify.js の label/preprocess の説明に `["@dev", "@develop"]` を追加

    ```js
    - //{@assert
    - //}@assert
    + //{@dev
    + //}@dev
    ```

5. function _if() をコンパクトにし、Help.assert() に機能を移譲。 console.error, throw new Error は Help.assert 内で行う

    ```js
    - //{@assert
    - function _if(value, fn, hint) {
    -     if (value) {
    -         var msg = fn.name + " " + hint;
    
    -         console.error(Valid.stack(msg));
    -         if (global["Help"]) {
    -             global["Help"](fn, hint);
    -         }
    -         throw new Error(msg);
    -     }
    - }
    - //}@assert
    
    + //{@dev
    + function _if(value, fn, hint) {
    +     if (global["Help"] && value) {
    +         global["Help"]["assert"](fn, hint);
    +     }
    + }
    + //}@dev
    ```

6. 最終行に WebModule idiom の説明を追加

    ```js
    - })((this || 0).self || global);
    + })((this || 0).self || global); // WebModule idiom
    ```