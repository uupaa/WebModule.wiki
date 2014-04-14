WebModule は、Mobile WebApplication に最適な JavaScript モジュールを作成し、提供する仕組みの総称です。

まずは、[WebModule](http://uupaa.github.io/Slide/slide/WebModule/index.html) のスライドをご覧ください。

WebModule をベースとしたモジュールを開発する具体的な流れについては、[WebModuleWorkflow](https://github.com/uupaa/WebModule/wiki/WebModuleWorkflow) を参照してください。

# WebModule の考え方

WebModule は、コンパクトで品質が保証されているモジュールを沢山用意することで、
部品の利用率を高めるというスタイルを推奨しています。

このような考え方は、  
UNIX では「一つのことを行い、またそれをうまくやるプログラムであるべき」「協調して動くプログラムであるべき」と表現され、  
["Zen of Python"](http://python-history.blogspot.jp/2009/01/pythons-design-philosophy.html)([日本語訳](http://python-history-jp.blogspot.jp/2009/04/python.html)) においても、以下の言葉で表現されています。

- Beautiful is better than ugly. (醜さよりも美しさ)
- Explicit is better than implicit. (不言実行よりも有言実行)
- Simple is better than complex. (複雑よりもシンプル)
- Complex is better than complicated. (入り組んだ１行よりも、複数行のコード)
- Flat is better than nested. (深い階層よりも平坦な階層)
- Sparse is better than dense. (過密なコードよりも疎なコード)
- Readability counts. (読みやすさに勝るものなし)
- If the implementation is hard to explain, it's a bad idea. (説明が大変なら、それは悪いアイディアだ)
- If the implementation is easy to explain, it may be a good idea. (説明が簡単なら、それはいいアイディアだろう)

さらに、WebModule では、

- 100〜300行ほどの小さな部品を推奨しています。それより大きくなりそうな場合は、分割を検討してください。
- テストがない/テストされていないモジュールは利用しないでください
- 時間がかかってもよいので、血の通った(分かりやすい)ドキュメントを書いてください。ドキュメントを隠さないでください
- モジュールの作者は、静的解析(カバレッジ)を突破し、一定の品質があることを証明してください
- どこでも動き、誰でも、どこからでも利用されるモジュールを目指してください

といったお願いをしています。



# WebModule の目的はソリューションの提供

WebModule の目標は、Module の API を策定したり、Loader ライブラリを提供することではなく、
コードが作成された後のライフサイクルも含めた品質管理と、
コンテンツを作成するためのワークフローを前進させる、ソリューションを提供することです。



# WebModule Overview

WebModule は、以下の要素から構成されています。

1. [WebModuleコードパターン][] をベースとした、どこでも動作するコードを書く下地を提供します
2. [Closure Compiler][] と連携し、実行速度とバイナリサイズを両立する仕組みを提供します
3. Node.js, Browser, WebWorkers の各環境で一斉にテストする仕組みを提供します
4. [JSHint][] や [Plato][] と連携し、コードの品質を改善し維持するための仕組みを提供します
5. ブラウザの DevTools と、GitHub/wiki(Markdown) を連携させるオンラインリファレンスを提供します
6. ソースコードとドキュメントを分離し、ドキュメントを拡充するための仕組みを提供します
7. モジュールの管理とエコシステム化のためのワークフローを提供します



## WebModuleコードパターンをベースとした、どこでも動作するコードを書く下地を提供します

[WebModuleコードパターン][] は新しいモジュールの設計パターンです。

WebModuleコードパターンに沿ってコードを生成することで、  
Node.js, Browser, WebWorkers などのあらゆる環境で動作する部品を記述できます。

[WebModule/lib/Zzz.js](https://github.com/uupaa/WebModule/blob/master/lib/Zzz.js) が WebModuleコードパターン で記述されています。



## Closure Compiler と連携し、実行速度とバイナリサイズを両立する仕組みを提供します

WebModule は、[Closure Compiler][] でコンパイルを行い、  
コードの短縮、難読化と、不要なコードの除去やインライン展開を行います(これは [Minify.js][] の機能です)。 

開発中は `$ npm run build`, `$ npm run build-simple` でテストを行い、  
リリース時は、`$ npm run build-release` で依存モジュールを結合した状態でビルドします。

Closure Compiler の機能により、  
[CommonJS][], [AMD][] スタイルで書かれたモジュールを WebModule モジュールと結合することも可能です。



## Node.js, Browser, WebWorkers の各環境で一斉にテストする仕組みを提供します

`$ npm run test` で、Node.js, Browser, WebWorkers の環境でテストを実行し結果を表示します。

また、`$ npm run build` でビルドしたコードでも同様のテストを行い、  
「ビルドしたコードが壊れている事に気付かずコミットしてしまった」という、  
ありがちなヒューマンエラーの発生を抑止します。




## JSHint や Plato と連携し、コードの品質を改善し維持するための仕組みを提供します

`$ npm run lint` で、コードのカバレッジ(静的解析)を行い、解析結果とこれまでの履歴をグラフで表示します。

![](http://gyazo.com/8e43b702ed63c8fa691fee550b8b8e59.png)

コードの複雑度を測定し、問題のある箇所を指摘します。  
将来問題が起きそうな箇所も表示します。

![](http://gyazo.com/6ef86bde1fab07584b92f3e9f9cc0ddd.png)



## ブラウザの DevTools と、GitHub/wiki(Markdown) を連携させるオンラインリファレンスを提供します

[Help.js][] を読み込んだ状態のブラウザで DevTools を開き、ブラウザのコンソールで `関数名.help` や `Help("関数名")` とタイプすることで、
オンラインリファレンスページへのリンクを表示します。

また同時に、関数を文字列として表示し、引数や戻り値の型情報をクイックに確認することができます。

![](http://gyazo.com/e45530fc9958071960fd106a13948a1a.png)

<pre>
> Foo.help

  function Foo(value) { // @arg Number: the value.
                        // @help: Foo
      this._value = value;
  }

  GitHub repository:
      <a href="https://github.com/uupaa/Foo.js">https://github.com/uupaa/Foo.js</a>
  GitHub wiki page:
      <a href="https://github.com/uupaa/Foo.js/wiki/Foo#wiki-foo">https://github.com/uupaa/Foo.js/wiki/Foo#wiki-foo</a>
  Google.search( Foo ):
      <a href="http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=Foo">http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=Foo</a>
</pre>


## ソースコードとドキュメントを分離し、ドキュメントを拡充するための仕組みを提供します

オンラインリファレンスにより、ソースコードの記述とドキュメントの記述タイミングを分離し、ドキュメントを拡充するための仕組みを提供します。

[WebModuleコードパターン] をベースにしたモジュールは、[とある理由](https://github.com/uupaa/Help.js/wiki/SourceCodeWithoutDocument) で [JavaDoc][] スタイルのコメントシステムを推奨していません。  
ソースコード内には詳細にコメントを書かず、残すべき情報は、GitHub/wiki に記述するようにします。

詳しくは、https://github.com/uupaa/Help.js/wiki/Help を参照してください。



## モジュールの管理とエコシステム化のためのワークフローを提供します

ここまでの事をまとめます。

- WebModule をベースに作業を進めると、色々とお得になる
    - 雛形(WebModuleコードパターン)があるため、モジュールの書き方でアレコレ迷う時間が不要になる
    - どこでも動作するコードを書ける
    - 実行速度とバイナリサイズを両立したコードを記述する下地が備わっている
    - テストの為の環境が備わっており、テストが可能なようにモジュールを設計することを強制される
    - カバレッジ環境が最初から備わっており、デグレードが可視化される
    - オンラインリファレンス(ドキュメント)を書くための環境が最初から備わっている
    - GitHub/wiki, Markdown によりドキュメントが外部化され、エコシステムが育ちやすい環境が備わっている
        - [移動中の5分, 会議前の10分といった、ちょっとした隙間時間でドキュメントを記述したりチェックすることができるようになる](https://github.com/uupaa/Help.js/wiki/SourceCodeWithoutDocument#helpjs-%E3%81%A7%E5%AE%9F%E7%8F%BE%E3%81%97%E3%81%9F%E3%81%8B%E3%81%A3%E3%81%9F%E3%81%93%E3%81%A8)


このように開発に必要な環境を一式提供することで、
コーディング作業がワークフロー化され、部品化が促進されます。



[WebModuleコードパターン]: https://github.com/uupaa/WebModule/wiki/WebModuleCodePattern
[WebModuleCodePattern]: https://github.com/uupaa/WebModule/wiki/WebModuleCodePattern
[Closure Compiler]: https://developers.google.com/closure/compiler/
[JSHint]: https://www.google.co.jp/search?q=JSHint
[Plato]: https://github.com/es-analysis/plato
[CommonJS]: https://www.google.co.jp/search?q=CommonJS
[AMD]: https://www.google.co.jp/search?q=AMD+module
[Minify.js]: https://github.com/uupaa/Minify.js
[Help.js]: https://github.com/uupaa/Help.js
[Test.js]: https://github.com/uupaa/Test.js
[JavaDoc]: http://en.wikipedia.org/wiki/Javadoc
[JSDoc]: http://usejsdoc.org/