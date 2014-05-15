WebModuleCodePattern change history

## 2014-05-15

1. ソースコードの先頭から @require: を除去し、 @cutoff を @preprocess に

    ```js
      // @name: Zzz.js
    - // @require: Valid.js
      // @cutoff: @assert @node
    ```

2. dependency module ブロックを追加

    ```js
    + // --- dependency module -----------------------------------
    ```

3. variable ブロックを local variable に変更

    ```js
    - // --- variable --------------------------------------------
    + // --- local variable --------------------------------------
    ```

4. 全ての @assert ブロックを @dev に変更し、Minify.js の preprocess に `["@dev", "@develop"]` を追加

    ```js
    - //{@assert
    - //}@assert
    + //{@dev
    + //}@dev
    ```

5. function _if() をコンパクトにし、Help.dump() に機能を移譲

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
    +     if (value) {
    +         throw Help.assert(fn, hint);
    +     }
    + }
    + //}@dev
    ```

6. 最終行に WebModule idiom の説明を追加

    ```js
    - })((this || 0).self || global);
    + })((this || 0).self || global); // WebModule idiom
    ```