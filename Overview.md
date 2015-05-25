[WebModule](./WebModule) はモジュールの管理とエコシステム化のためのワークフローといった新しいフォーマットを提供します。  
以下の特徴を備えています。

1. どこでも動作するコードを書くための雛形を提供します
    - [WebModulePattern][] を提供しています
    - モジュールの書き方で試行錯誤したり、どうしようかと迷う時間をカットできます
    - WebModule のフォーマットに沿ったコードは単体のライブラリとしても利用できます。WebModule が時代遅れになる日が来ても、コードの大部分はそのまま利用できるでしょう
    - node.js用のコードをChromeでビジュアルにステップ実行する仕組みなども提供します
    - Node.js, Browser, WebWorkers, iOS Simulator, node-webkit の5つの環境でテストを実行し、どこでも動作するコードであることを保証できます
    - git push を行うと、Travis-CI による自動テストが行われ、結果が通知されます
        - 手動 + 自動テストの仕組みを備える事で、安心して開発を進めることができます
    - Minify 前のソースコードと、Minify 後のソースコードを一度にテストすることで、Closure Compiler の ADVANCED_OPTIMIZATIONS によるリネーム事故とは無縁になります。
    - プログラマーには、テストが可能なようにモジュールを設計することを強制します

2. Google が提供する [Closure Compiler][] を使ってコードを最適化します
    - デフォルトでは Closure Compiler の ADVANCED_OPTIMIZATIONS モードでコンパイルします
        - リネーム、不要コードの削除、インライン化が行われ、高速で小さなコードが生成されます
    - デバッグ用ビルドの他に、依存関係を解消した状態のリリース用のビルドを行えます
    - ソースコードが負債化しません
        - Closure Compiler を採用している WebModule は、  
          将来に渡って ES6, ES7 のメリットを速やかに取り込める事がほぼ確定しています。  
          ES6 や ES7 の仕様に左右されがちな AltJS とはこの点が大きく異なります

3. コードの品質を可視化し、維持する仕組みを提供します
    - コードの品質を検査する ESLint, JSHint と連携します
    - 品質を可視化するカバレッジツール [Plato][] と連携します
    - 品質劣化(デグレード)はグラフで Plato が生成するグラフにより可視化されます。品質の劣化に気がつくことができます

4. オンラインリファレンスという新しい提案をしています
    - ブラウザの DevTools と、GitHub + wiki を連携させた検索システムを提案しています
    - ドキュメントはオンラインに Markdown で書きます
    - ドキュメントは誰でも参照できます。GitHub の権限を持っている人は書き換えることもできます

5. ソースコードとドキュメントを分離し、ドキュメントを拡充するための仕組みを提供します
    - GitHub + wiki にドキュメントが外部化され、エコシステムが育ちやすい環境が備わっています
    - [移動中の5分, 会議前の10分といった、ちょっとした隙間時間でドキュメントを記述したりチェックすることができるようになります](https://github.com/uupaa/Help.js/wiki/SourceCodeWithoutDocument#helpjs-%E3%81%A7%E5%AE%9F%E7%8F%BE%E3%81%97%E3%81%9F%E3%81%8B%E3%81%A3%E3%81%9F%E3%81%93%E3%81%A8)

以下のエントリでは、これらについて、より詳細に説明します。

## WebModule コードパターンをベースとした、どこでも動作するコードを書く下地を提供します

[WebModulePattern][] は新しいモジュールの設計パターンです。

WebModulePatternに沿ってコードを生成することで、  
Node.js, Browser, WebWorkers, node-webkit などのあらゆる環境で動作する部品を記述できます。



## Closure Compiler と連携し、実行速度とバイナリサイズを両立する仕組みを提供します

WebModule は、[ClosureCompiler][] でコンパイルを行い、  
コードの短縮、難読化と、@lable で指定された不要なコードの除去(プリプロセス)やインライン展開を行います。

開発中は `$ npm run min` でデバッグ用のビルドを行い、  
リリース時は、`$ npm run build` で依存モジュールを結合した状態でビルドができます。


## ESLint, JSHint や Plato と連携し、コードの品質を改善し維持するための仕組みを提供します

`$ npm run score` で、コードのカバレッジ(静的解析)を行い、解析結果とこれまでの履歴をグラフで表示します。

![](http://gyazo.com/8e43b702ed63c8fa691fee550b8b8e59.png)

コードの複雑度を測定し、問題のある箇所を指摘します。将来問題が起きそうな箇所も表示します。

![](http://gyazo.com/6ef86bde1fab07584b92f3e9f9cc0ddd.png)



## ブラウザの DevTools と、GitHub/wiki(Markdown) を連携させるオンラインリファレンスを提供します

ブラウザで WebModule のユニットテストページを開き、 DevTools のコンソールで `関数名.help` や `Help("関数名")` とタイプすることで、
オンラインリファレンスページへのリンクを表示します。

関数の内容をダンプし、引数や戻り値の型情報をクイックに確認することもできます。

![](http://gyazo.com/e45530fc9958071960fd106a13948a1a.png)

<pre>
> MyExample.help

  function MyExample(value) { // @arg Number: the value.
      this._value = value;
  }

  GitHub repository:
      <a href="https://github.com/uupaa/MyExample.js">https://github.com/uupaa/MyExample.js</a>
  GitHub wiki page:
      <a href="https://github.com/uupaa/MyExample.js/wiki/MyExample">https://github.com/uupaa/MyExample.js/wiki/MyExample</a>
  Google.search( MyExample ):
      <a href="http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=MyExample">http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=MyExample</a>
</pre>


## ソースコードとドキュメントを分離し、ドキュメントを拡充するための仕組みを提供します

オンラインリファレンスにより、ソースコードの記述とドキュメントの記述タイミングを分離し、ドキュメントを拡充するための仕組みを提供します。

[WebModulePattern][] をベースにしたモジュールは、[とある理由](https://github.com/uupaa/Help.js/wiki/SourceCodeWithoutDocument) で [JavaDoc][] スタイルのコメントシステムを推奨していません。  
ソースコード内には詳細にコメントを書かず、残すべき情報は、GitHub/wiki に記述するようにします。

詳しくは、https://github.com/uupaa/Help.js/wiki/Help を参照してください。




このように開発に必要な環境を一式提供することで、
コーディング作業がワークフロー化され、部品化が促進されます。




[WebModulePattern]: https://github.com/uupaa/WebModule/wiki/WebModulePattern
[Closure Compiler]: https://developers.google.com/closure/compiler/
[ClosureCompiler]: https://developers.google.com/closure/compiler/
[JSHint]: https://www.google.co.jp/search?q=JSHint
[Plato]: https://github.com/es-analysis/plato
[Compile.js]: https://github.com/uupaa/Compile.js
[Minify.js]: https://github.com/uupaa/Minify.js
[Help.js]: https://github.com/uupaa/Help.js
[JavaDoc]: http://en.wikipedia.org/wiki/Javadoc
[Travis-CI]: https://travis-ci.org/
