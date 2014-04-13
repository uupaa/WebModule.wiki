# WebModules

| module name       | kind                    | target   | state   | function      |
|-------------------|-------------------------|----------|---------|----------------|
| [AudioSpec.js][]  | Sound, Spec, Detection  | Browser  | Stable  | サポートしているサウンドフォーマットの特定 |
| [Base64.js][]     | Codec, Polyfill         | All      | Stable  | Base64 の実装  |
| [Browser.js][]    | Spec, Detection         | Browser  | Experimental | ブラウザ, レンダリングエンジン, 利用言語, コネクション数の特定 |
| [ByteArray.js][]  | Codec, UTF8, Array      | All      | Stable  | UINT8に特化したユティリティ機能を提供 |
| [ClassExtend.js][] | OOP, Class             | All      | Stable  | ES5 環境においてクラスベースOOPを提供 |
| [Clock.js][]      | Clock, Timer            | All      | Unstable | Vsyncを考慮したマスタークロックを提供。負荷軽減と簡便性 |
| [Clone.js][]      | StructuredClone         | All      | Experimental | オブジェクトのクローン機能を提供 |
| [Console.js][]    | Polyfill                | Worker   | Experimental | WebWorkers 上で console.log を提供 |
| [Device.js][]     | Spec, Device, Detection | All      | Unstable | デバイスカタログによるデバイスの静的なスペック情報を提供 |
| [Doubler.js][]    | Codec                   | All      | Experimental | SQLite に 2〜2.5倍のバイナリデータを格納するコーデックを提供 |
| [Easing.js][]     | Animation               | All      | Stable  | 低負荷で高速な Easing 関数を提供 |
| [ES.js][]         | ES5, ES6, Polyfill      | All      | Unstable | ES5, ES6 の Polyfill を提供 |
| [EventListener.js][] | EventListener        | All      | Unstable | addEventListener, removeEventLister のベース部分の機能を提供 |
| [Extend.js][]     | Extend, Mixin, Polyfill | All      | Stable  | Object.defineProperty による NativeObject の拡張 |
| [Foo.js][]        | WebModule, Example      | All      | Stable  | WebModule 学習用 |
| [Help.js][]       | OnlineReference         | Browser  | Stable  | ブラウザと連携したオンラインリファレンスの実装, 脱JavaDoc |
| [HMAC.js][]       | HMAC                    | All      | Stable  | HMAC_MD5 と HMAC_SHA1 の実装 |
| [JSON.js][]       | Tools, JSON             | Node.js  | Stable  | コマンドライン用のJSON変換機能を提供。ツールチェーン向け |
| [Mail.js][]       | MessagePassing          | All      | Experimental | メッセージパッシングを提供。疎結合の促進 |
| [Matrix2D.js][]   | Matrix, 2D              | All      | Stable  | SVG, Canvas 用の2D Matrix を提供 |
| [MD5.js][]        | Codec                   | All      | Stable  | MD5 の実装 |
| [Minify.js][]     | Tools, Compiler, Minifier | Node.js  | Stable  | ClosureCompiler, Minifier を提供, モジュールの結合 |
| [NodeProxy.js][]  | XHR, Polyfill           | Node.js  | Experimental | Node.js 上で XMLHttpRequest の基本機能を提供 |
| [PageVisibilityEvent.js][] | Event, UI, Polyfill | Browser  | Stable  | Page Visibility Event の実装 |
| [ParticleBench.js][] | Bench, Worker, TestBed | Browser | Stable | ブラウザ負荷の測定と、適当な負荷を与える部品を提供 |
| [Plato.js][]      | Tools, CodeCoverage     | Node.js  | Stable  | コードの静的カバレッジ, コードの品質を見える化 |
| [Proxy.js][]      | XHR, Polyfill           | Browser, Worker | Experimental | XMLHttpRequest のラッパー機能。キャッシュ付きプロキシのベースとなる機能を提供 |
| [Ruby.js][]       | Ruby                    | All      | Experimental | Ruby の Array, String, Number の便利関数群を実装 |
| [SHA1.js][]       | Codec                   | All      | Stable  | SHA1 の実装 |
| [Sort.js][]       | Sort                    | All      | Stable  | Natソート(人間的なソート), ランダムソートを提供 |
| [Sound.js][]      | Sound, SoundSplite, Mobile | Browser  | Under Construction | モバイルブラウザ対応のサウンド再生機能を提供 |
| [Spec.js][]       | Spec, Detection         | All      | Stable  | スペック検出のための基本機能を提供 |
| [Task.js][]       | Task, Flow, Async       | All      | Stable  | 同期/非同期,並列/直列,待ち合わせ機能を提供 |
| [Test.js][]       | Test                    | All      | Stable  | WebModuleがどこでも動く事を保証する機能を提供 |
| [UID.js][]        | ID, Example             | All      | Stable  | WebModule 学習用 |
| [URI.js][]        | URI, URL                | All      | Stable  | URLの変換と分解,エラーチェックなどの便利機能を提供 |
| [UserAgent.js][]  | Browser, Detection      | Browser  | Stable  | ユーザエージェント文字列からブラウザを特定 |
| [UTF8.js][]       | Unicode, UTF8, Codec    | All      | Stable  | UTF16とUTF8の相互変換 |
| [Valid.js][]      | Assert, Validator       | All      | Stable  | Assertion, 型チェック, キーワードチェック機能を提供 |
| [Watch.js][]      | Tools                   | Node.js  | Stable  | ツールチェーン用のwatch機能を提供 |
| [WebModule][]     | WebModule               | All      | Stable  | WebModule のひな形を生成する機能を提供 |
| [WebWorker.js][]  | Worker                  | Browser  | Unstable | Worker と対話するためのラッパーを提供 |
| [WordArray.js][]  | Code, UCS2, Array       | All      | Stable  | UINT16に特化したユティリティ機能を提供 |
| [XORShift.js][]   | Random                  | All      | Stable  | 再現性のある乱数を生成 |





[AudioSpec.js]: https://github.com/uupaa/AudioSpec.js/wiki/AudioSpec
[Base64.js]: https://github.com/uupaa/Base64.js/wiki/Base64
[Browser.js]: https://github.com/uupaa/Browser.js/wiki/Browser
[ByteArray.js]: https://github.com/uupaa/ByteArray.js/wiki/ByteArray
[ClassExtend.js]: https://github.com/uupaa/ClassExtend.js/wiki/ClassExtend
[Clock.js]: https://github.com/uupaa/Clock.js/wiki/Clock
[Clone.js]: https://github.com/uupaa/Clone.js/wiki/Clone
[Console.js]: https://github.com/uupaa/Console.js/wiki/Console
[Device.js]: https://github.com/uupaa/Device.js/wiki/Device
[Doubler.js]: https://github.com/uupaa/Doubler.js/wiki/Doubler
[Easing.js]: https://github.com/uupaa/Easing.js/wiki/Easing
[ES.js]: https://github.com/uupaa/ES.js/wiki/ES
[EventListener.js]: https://github.com/uupaa/EventListener.js/wiki/EventListener
[Extend.js]: https://github.com/uupaa/Extend.js/wiki/Extend
[Foo.js]: https://github.com/uupaa/Foo.js/wiki/Foo
[Help.js]: https://github.com/uupaa/Help.js/wiki/Help
[HMAC.js]: https://github.com/uupaa/HMAC.js/wiki/HMAC
[JSON.js]: https://github.com/uupaa/JSON.js/wiki/JSON
[Mail.js]: https://github.com/uupaa/Mail.js/wiki/Mail
[Matrix2D.js]: https://github.com/uupaa/Matrix2D.js/wiki/Matrix2D
[MD5.js]: https://github.com/uupaa/MD5.js/wiki/MD5
[Minify.js]: https://github.com/uupaa/Minify.js/wiki/Minify
[NodeProxy.js]: https://github.com/uupaa/NodeProxy.js/wiki/NodeProxy
[PageVisibilityEvent.js]: https://github.com/uupaa/PageVisibilityEvent.js/wiki/PageVisibilityEvent
[ParticleBench.js]: https://github.com/uupaa/ParticleBench.js/wiki/ParticleBench
[Plato.js]: https://github.com/uupaa/Plato.js/wiki/Plato
[Proxy.js]: https://github.com/uupaa/Proxy.js/wiki/Proxy
[Ruby.js]: https://github.com/uupaa/Ruby.js/wiki/Ruby
[SHA1.js]: https://github.com/uupaa/SHA1.js/wiki/SHA1
[Sort.js]: https://github.com/uupaa/Sort.js/wiki/Sort
[Sound.js]: https://github.com/uupaa/Sound.js/wiki/Sound
[Spec.js]: https://github.com/uupaa/Spec.js/wiki/Spec
[Task.js]: https://github.com/uupaa/Task.js/wiki/Task
[Test.js]: https://github.com/uupaa/Test.js/wiki/Test
[UID.js]: https://github.com/uupaa/UID.js/wiki/UID
[URI.js]: https://github.com/uupaa/URI.js/wiki/URI
[UserAgent.js]: https://github.com/uupaa/UserAgent.js/wiki/UserAgent
[UTF8.js]: https://github.com/uupaa/UTF8.js/wiki/UTF8
[Valid.js]: https://github.com/uupaa/Valid.js/wiki/Valid
[Watch.js]: https://github.com/uupaa/Watch.js/wiki/Watch
[WebModule]: https://github.com/uupaa/WebModule/wiki/WebModule
[WebWorker.js]: https://github.com/uupaa/WebWorker.js/wiki/WebWorker
[WordArray.js]: https://github.com/uupaa/WordArray.js/wiki/WordArray
[XORShift.js]: https://github.com/uupaa/XORShift.js/wiki/XORShift
