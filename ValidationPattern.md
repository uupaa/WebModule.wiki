## Validation (Assertion) Pattern

`$ node ../WebModule/clone` コマンドで生成される [lib/モジュール名.js](https://github.com/uupaa/WebModule/blob/master/lib/REPOSITORY_NAME.js) には、[Valid.js][] を使った Validation Pattern が組み込まれています。

[http://uupaa.hatenablog.com/entry/2014/05/19/060735](こちら)も参照してください。


### 引数の範囲チェックと型チェック

@dev ブロックを使った、引数の範囲チェックと型チェックのパターンです。チェックは実行時に行われます。

```js
//{@dev
    Valid.args(関数名, arguments);
//}@dev
```

### バリデーションテストの例

Valid のテストに失敗すると、

![](http://gyazo.com/33872686391e379c1f010a799ae8af34.png)

のように、デバッグ情報をダンプします。  

- 直近のコールスタック
- 関数のダンプ(ハイライト表示されている部分に問題があります)
- WebModule のリファレンスページ または MDN 検索用のリンク
- Google 検索用のリンク

リンクをクリックすると、新しいタブが開き、必要な情報が得られるようになっています。


[Valid.js]: https://github.com/uupaa/Valid.js/wiki/Valid/
