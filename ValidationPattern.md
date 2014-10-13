## Validation (Assertion) Pattern

`$ node ../WebModule/clone` コマンドで生成される [lib/モジュール名.js](https://github.com/uupaa/WebModule/blob/master/lib/REPOSITORY_NAME.js) には、[Valid.js][] を使った Validation Pattern が組み込まれています。

http://uupaa.hatenablog.com/entry/2014/05/19/060735 も参照してください。


### 引数の範囲チェックと型チェック

`$args(関数名, arguments)` は関数の内側に埋め込まれたコメントを読み解き、引数の範囲チェックと型チェックを自動的に行います。チェックは実行時に行われます。

```js
function method(arg) { // @arg String

//{@dev
    $args(method, arguments);
//}@dev

   :
}
```

これ以外にも、`$valid($type(オブジェクト, 型名), 関数, "ヒント")` や、 `$valid($keys(...), ...)` などがあります。

### バリデーションテストの例

バリデーションテストに失敗すると、

![](http://gyazo.com/33872686391e379c1f010a799ae8af34.png)

のように、デバッグ情報をダンプします。  

- 直近のコールスタック
- 関数のダンプ(ハイライト表示されている部分に問題があります)
- WebModule のリファレンスページ または MDN 検索用のリンク
- Google 検索用のリンク

リンクをクリックすると、新しいタブが開き、必要な情報が得られるようになっています。


[Valid.js]: https://github.com/uupaa/Valid.js/wiki/Valid/