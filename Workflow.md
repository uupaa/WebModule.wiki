このエントリでは、開発環境の構築と、お試しモジュール(MyExample.js)を作成し、モジュールを npm に公開する方法について説明します。

## 環境構築

[開発環境を ~/workspace 以下に構築します](./init)

## モジュールを格納するリポジトリを作成する

[MyExample.js リポジトリを GitHub で作成し ~/workspace 以下にクローンします](./git-clone)

## 必要なファイルをコピーする

[MyExample.js に必要なファイルを WebModule からコピーします](./npm-run-scripts#npm-run-setup)

## 開発環境を整える

[開発環境の検査と状態を整えます](./npm-run-scripts#npm-run-sync)。

[ディレクトリ構成](./DirectoryEntry) も参考にしてください。

## package.json を編集

package.json を編集します

- [必要なモジュールを追加](./AddDependenciesToPackageJSON)します
- [ビルドターゲットの設定とモジュールを構成するソースコードを指定](./BuildTarget)します

## 実装とテスト

モジュールの実体は [lib/MyExample.js](./Implement) にあります。

- 実装を始める前に[実装ポリシー](./Policy) を一読ください
- `npm run lint` で MyExample.js/lib 以下の js ファイルの Syntax を検査できます
- 関数を1つ追加するごとに、test/testcase.js にテストコードを記述し[ユニットテスト](./UnitTest)を実施してください

## カバレッジ

十分にテストができたらコードの品質を測定しましょう。[`npm run score`](./Coverage) コマンドで品質を検査するツールが起動します。

## README の記述

モジュールの作成と品質の確認が終わったら、MyExample.js の [README.md](./README.md) を修正します。  
サンプルコードや API spec などより詳細なドキュメントを書きたい場合は README.md ではなく wiki に記述し README からリンクします。

## 検索キーワードの追加

[検索用のキーワード](./AddSearchKeyword) を package.json に埋め込みます。

## 公開

`npm t`, `npm run lint` や `npm run score` で十分に品質を確保できたら、いよいよ世界に向けて公開です。

公開は簡単です、いつもの `git push` コマンドと `npm publish` を実行するだけです。

```sh
$ npm run patch                     <-- 初めて publish する場合はこのコマンドは省略できます

$ git add .

$ git commit -m "first commit"      <-- メッセージの内容はお好みで
$ git push

$ npm publish
```

2回目以降は忘れずに `npm run patch` コマンドを実行し、package.json の patch version を +1 するようにしてください。  
(これを忘れると npm publish でエラーになります)




## ドキュメントを書きましょう

公開が終わったら[ドキュメントを書きましょう](./WriteDocument)。  
(むしろ最初にドキュメントを書いてからコードを書いても良いでしょう)


## Congratulations

お疲れ様でした! :satisfied: :beers:








[WebModule]: https://github.com/uupaa/WebModule/wiki/WebModule
[repositories]: https://github.com/uupaa?tab=repositories
[Closure Compiler]: https://developers.google.com/closure/compiler/
[JSHint]: https://www.google.co.jp/search?q=JSHint
[Plato]: https://github.com/es-analysis/plato


