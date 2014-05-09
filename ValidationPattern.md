## Validation (Assertion) Pattern

`$ node WebModule/clone` コマンドで生成される [lib/モジュール名.js](https://github.com/uupaa/WebModule/blob/master/lib/Zzz.js) には、[Valid.js][] を使った Validation Pattern が組み込まれています。

### `//{@assert ... //}@assert` による、引数の範囲チェックと型チェック

@assert ブロックを使った、引数の範囲チェックと型チェックのパターンです。チェックは実行時に行われます。

```js
//{@assert
    _if(!Valid.type(変数名, "型1/型2"), 関数名, "コードハイライト");
//}@asseer
```

_if 関数の実装です。

```js
//{@assert
function _if(value, fn, hint) {
    if (value) {
        var msg = fn.name + " " + hint;

        console.error(Valid.stack(msg));
        if (global["Help"]) {
            global["Help"](fn, hint);
        }
        throw new Error(msg);
    }
}
//}@assert
```
