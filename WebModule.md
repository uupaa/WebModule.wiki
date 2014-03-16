WebModule は、Mobile WebApplication に最適な JavaScript モジュールを作成し、提供する仕組みの総称です。  

WebModule の目標は、Module Loader ライブラリを提供して終わりではなく、
コードが作成された後のライフサイクルも含めた品質管理と、コンテンツを作成するためのワークフローを前進させることです。

WebModule は、以下の要素から構成されています。

1. [WebModuleCodePattern][] をベースとした、どこでも動作するコードを書く下地を提供します
2. [Closure Compiler][] と連携し、実行速度とバイナリサイズを両立する仕組みを提供します
3. Node.js, Browser, WebWorkers の各環境で一括テストする仕組みを提供します
4. [JSHint][] や [Plato][] と連携し、コードの品質を改善し維持するための仕組みを提供します
5. ブラウザの DevTools と、GitHub/wiki(Markdown) を連携させるオンラインリファレンスを提供します
6. オンラインリファレンスにより、ソースコードの記述とドキュメントの記述タイミングを分離し、ドキュメントを拡充するための仕組みを提供します
7. モジュールの管理と運営のためのワークフローを提供します



## WebModuleCodePattern をベースとした、どこでも動作するコードを書く下地を提供します

[WebModuleCodePattern][] は新しいモジュールの設計パターンです。

WebModuleCodePattern に沿ってコードを生成することで、
Node.js, Browser, WebWorkers などのあらゆる環境で動作する部品を記述できます。

[WebModule/lib/Zzz.js](https://github.com/uupaa/WebModule/blob/master/lib/Zzz.js) が WebModuleCodePattern で記述されています。



## Closure Compiler と連携し、実行速度とバイナリサイズを両立する仕組みを提供します

WebModule は、[Closure Compiler][] でコンパイルを行い、
コードの短縮、難読化と、不要なコードの除去やインライン展開を行います([Minify.js][] の機能です)。 

開発中は `$ npm run build`, `$ npm run build-simple` でテストを行い、
`$ npm run build-release` で依存モジュールを結合した状態でビルドします。

Closure Compiler の機能により、[CommonJS][], [AMD][] スタイルで書かれたモジュールを
WebModule と結合した状態でコンパイルすることも可能です。

`$ npm run tcs` で TypeScript のコードのビルドもサポートしています。 



## Node.js, Browser, WebWorkers の各環境で一括テストする仕組みを提供します

`$ npm run test` で、Node.js, Browser, WebWorkers の環境でテストを実行し結果を表示します。

また、`$ npm run build` でビルドしたコードでも同様のテストを行い、
「ビルド後のコードが動作していない事に気が付かずコミットしていた」という、
ありがちなヒューマンエラーが発生する可能性をゼロにします。



## JSHint や Plato と連携し、コードの品質を改善し維持するための仕組みを提供します

`$ npm run lint` で、コードのカバレッジ(静的解析)を行い、結果とこれまでの履歴をグラフで表示します。

![](http://gyazo.com/8e43b702ed63c8fa691fee550b8b8e59.png)

コードの複雑度が測定され、問題のある箇所と、将来問題が起きそうな箇所がプロットされます。

![](http://gyazo.com/6ef86bde1fab07584b92f3e9f9cc0ddd.png)



## ブラウザの DevTools と、GitHub/wiki(Markdown) を連携させるオンラインリファレンスを提供します

[Help.js][] を読み込んだ状態のブラウザで DevTools を開き、ブラウザのコンソールで `関数名.help` や `Help("関数名")` とタイプすることで、
オンラインリファレンスページへのリンクを表示します。

また同時に、関数を文字列として表示し、引数や戻り値の型情報をクイックに確認することができます。

![](http://gyazo.com/e45530fc9958071960fd106a13948a1a.png)

```sh
> Foo.help

function Foo() { // @help: Foo
}

GitHub wiki page:
    https://github.com/uupaa/Foo.js/wiki/Foo#wiki-foo
Google.search( Foo ):
    http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=Foo
JavaScriptSpec.search( Foo ):
   http://www.google.com/search?btnI=I%27m+Feeling+Lucky&lr=lang_ja&ie=UTF-8&oe=UTF-8&q=MDN%20Foo"
```


## オンラインリファレンスにより、ソースコードの記述とドキュメントの記述タイミングを分離し、ドキュメントを拡充するための仕組みを提供します

WebModule をベースにしたモジュールはJSDocを推奨していません。  
ソースコード内には詳細にコメントを書かず、書くべき情報があれば、GitHub/wiki に記述するようにします。

詳しくは、https://github.com/uupaa/Help.js/wiki/Help を参照してください。



## モジュールの管理と運営のためのワークフローを提供します

ここまでの事をまとめます。

- WebModule はモジュールの雛形を提供する
- WebModule をベースに作業を進めると、以下の特典が受けられる
    - 雛形があるので、モジュールの書き方でアレコレ迷う時間が不要になる
    - どこでも動作するコードを書ける
    - 実行速度とバイナリサイズを両立したコードを記述する下地が備わっている
    - テストの為の環境が備わっており、テストが可能なようにモジュールを設計することを強制される
    - カバレッジ環境が最初から備わっており、デグレードが可視化される
    - オンラインリファレンス(ドキュメント)を書くための環境が最初から備わっている
    - GitHub/wiki, Markdown によりドキュメントが外部化され、エコシステムが育ちやすい環境が備わっている


このように開発に必要な環境を一式提供することで、
コーディング作業がワークフロー化され、部品化が促進されます。

また、「テストを書かない」「動けばよい」「ドキュメントを書かない」といった、
低質なエンジニアリングを予防するためにも機能します。


