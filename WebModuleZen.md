# [WebModule](https://github.com/uupaa/WebModule/wiki/WebModule) の考え方

[WebModule](https://github.com/uupaa/WebModule/wiki/WebModule) は、コンパクトで品質が保証されているモジュールを沢山用意することで、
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
[Travis-CI]: https://travis-ci.org/