このエントリでは、開発環境の構築と、お試しモジュール(MyExample.js)を作成し、モジュールを npm に公開する方法について説明します。

## 開発環境の構築

開発環境を構築します。

- 必要なソフトウェアを[インストール](./Install)します
- WebModule をローカルにクローンします。  
    [チュートリアル環境](./Enviromnet)を参照してください

    ```sh
    $ mkdir ~/workspace
    $ cd ~/workspace
    $ git clone git@github.com:uupaa/WebModule.git
    ```

- モジュールを格納するリポジトリを作成し、ローカルにクローンします
    - MyExample.js [リポジトリを GitHub で作成](./git-clone#create-repository)します
    - 作成したリポジトリを ~/workspace に[クローン](./git-clone#clone-to-local)します

- 必要なファイルをコピーします
    - MyExample.js に必要なファイルを ~/workspace/WebModule からコピーします
    - [`node ../WebModule/run/setup`](./npm-run-scripts#node-webmodulerunsetup) コマンドを実行します

- 開発環境を整えます
    - [`npm run sync`](./npm-run-scripts#npm-run-sync) コマンドを実行します

開発環境を整えた後は、このような[ディレクトリ構成](./DirectoryEntry)になります。

## package.json を編集

[package.json を編集](./package.json)します

- [必要なモジュールを追加](./AddDependencies)します
- [ビルドターゲットの設定](./BuildTarget)とモジュールを構成するソースコードを指定します

## 実装とテスト

[lib/MyExample.js](./Implement) をエディタで開き実装を開始します。

- 実装を始める前に[実装ポリシー](./Zen#policy) を一読ください
- [`npm run lint`](./npm-run-scripts#npm-run-lint) コマンドで lib/*.js の Syntax を検査できます
- 関数を1〜2つ追加するごとに、test/testcase.js に [テストコードを追記](./UnitTest)し  
  [`npm t`](./npm-run-scripts#npm-t) でユニットテストを実行してください

## カバレッジ

十分にテストができたらコードの品質を測定します。

- [`npm run score`](./Coverage) コマンドを実行します

## README の修正

モジュールの作成と品質の確認が終わったら、MyExample.js の [README.md](./README.md) を修正します。

## 検索キーワードの追加

[検索用のキーワード](./AddSearchKeyword) を package.json に埋め込みます。

## 公開

`npm t`, `npm run lint` や `npm run score` で十分に品質を確保できたら、いよいよ公開です。

公開は簡単です。いつもの `git push` コマンドと、 `npm publish` を実行するだけです。

```sh
$ npm run patch                 <-- 初回は省略できます

$ git add .

$ git commit -m "first commit"  <-- メッセージの内容はお好みで
$ git push

$ npm publish
```

2回目からは [`npm run patch`](./npm-run-scripts#npm-run-patch) コマンドを実行し、package.json の patch version を +1 してください。  
(これを忘れると npm publish でエラーになります)




## ドキュメント(Spec)を書きます

公開が終わったら[ドキュメントを書きます](./WriteDocument)。  
(むしろ最初にドキュメントを書いてからコードを書いても良いでしょう)


## Congratulations

お疲れ様でした! :satisfied: :beers:




