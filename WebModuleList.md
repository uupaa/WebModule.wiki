現在提供している WebModule の一覧です。  

まだまだ数は少ないですが、鋭意作成中です
(過去100日でおよそ43個の WebModule が作成されています)。

この表にない WebModule は、 `$ npm search webmodule` で検索することができます。

| WebModule name                | [Target][]    | Function                                        | Tag                              |
|-------------------------------|---------------|-------------------------------------------------|----------------------------------|
| [AudioSpec.js][]              | B--           | サウンドの可否と利用可能なフォーマットの特定    | Sound, Spec, Detection           |
| [Base64.js][]                 | BWN           | Base64 の実装                                   | Codec, Polyfill                  |
| [Browser.js][]                | B--           | ブラウザ, エンジン, 言語, 接続本数の特定        | Spec, Detection                  |
| [ClassExtend.js][]            | BWN           | クラスベースOOP                                 | OOP, Class                       |
| [Clock.js][]                  | BWN           | 負荷軽減を目的としたベースクロックを提供        | Clock, Timer, Animation          |
| [Clone.js][]                  | BWN           | オブジェクトのクローン                          | StructuredClone                  |
| [Console.js][]                | BWN           | console.log                                     | Polyfill                         |
| [DataType.js][]               | BWN           | DataType conversion                             | DataType, unit, clone            |
| [Device.js][]                 | BWN           | デバイスの静的なスペック情報                    | Spec, Device, Detection          |
| [Doubler.js][]                | BWN           | バイナリデータを2倍圧縮(SQLite用)               | Codec                            |
| [Easing.js][]                 | BWN           | Easing 関数                                     | Animation                        |
| [ES.js][]                     | BWN           | ES5, ES6 の Polyfill                            | ES5, ES6, Polyfill               |
| [EventListener.js][]          | BWN           | イベントリスナの基本機能                        | EventListener                    |
| [Extend.js][]                 | BWN           | ES5に準拠した NativeObject の拡張               | Extend, Mixin, Polyfill          |
| [Foo.js][]                    | BWN           | WebModule 学習用                                | WebModule, Example               |
| [Help.js][]                   | B-N           | ブラウザと連携したオンラインリファレンス        | OnlineReference                  |
| [HMAC.js][]                   | BWN           | HMAC_MD5, HMAC_SHA1                             | HMAC                             |
| [JSON.js][]                   | --N           | ツールチェーン用JSON変換機能                    | Tools, JSON                      |
| [Mail.js][]                   | BWN           | メッセージパッシング。疎結合の促進              | MessagePassing                   |
| [Matrix2D.js][]               | BWN           | SVG, Canvas 用の2D Matrix                       | Matrix, 2D                       |
| [MessagePack.js][]            | BWN           | MessagePack TypedArray version                  | MessagePack, Codec               |
| [MD5.js][]                    | BWN           | MD5                                             | Codec                            |
| [Minify.js][]                 | --N           | ClosureCompiler, Minifier, モジュールの結合     | Tools, Compiler, Minifier        |
| [NodeProxy.js][]              | --N           | Node.js 向け XMLHttpRequest 互換機能            | XHR, Polyfill                    |
| [PageVisibilityEvent.js][]    | B--           | Page Visibility Event                           | Event, UI, Polyfill              |
| [ParticleBench.js][]          | B--           | FPSの測定と、負荷試験用                         | Bench, Worker, TestBed           |
| [Plato.js][]                  | --N           | コードカバレッジ, 品質の見える化                | Tools, CodeCoverage              |
| [Proxy.js][]                  | BW-           | XMLHttpRequest wrapper<br />キャッシュプロキシ  | XHR, Polyfill                    |
| [Random.js][]                 | BWN           | 再現性のある乱数生成器                          | Random                           |
| [Reflection.js][]             | BWN           | Reflection API                                  | Reflection                       |
| [Ruby.js][]                   | BWN           | Array, String, Number のユティリティ機能        | Ruby, Utility                    |
| [SHA1.js][]                   | BWN           | SHA1                                            | Codec                            |
| [Sort.js][]                   | BWN           | Natソート, ランダムソート                       | Sort                             |
| [Sound.js][]                  | B--           | モバイル対応のBGM,SE再生機能                    | Sound, SoundSplite               |
| [Spec.js][]                   | BWN           | スペック                                        | Spec, Detection                  |
| [Task.js][]                   | BWN           | 同期/非同期,並列/直列,待ち合わせ                | Task, Flow, Async                |
| [Test.js][]                   | BWN           | 6通りの環境で同時にテスト                       | Test                             |
| [UID.js][]                    | BWN           | WebModule 学習用                                | ID, Example                      |
| [URI.js][]                    | BWN           | URLの変換と分解,ユティリティ                    | URI, URL, Utility                |
| [UserAgent.js][]              | B--           | ユーザエージェントから機種IDを特定              | Browser, Detection               |
| [UTF8.js][]                   | BWN           | UTF16とUTF8の相互変換                           | Unicode, UTF8, Codec             |
| [Valid.js][]                  | BWN           | Assertion, 型とプロパティをチェック             | Assert, Validator                |
| [Watch.js][]                  | --N           | ツールチェーン用のwatch機能                     | Tools                            |
| [WebModule][]                 | BWN           | WebModule のひな形を生成                        | WebModule                        |
| [WebWorker.js][]              | B--           | Worker wrapper                                | Worker                           |

## 削除されたWebModule

統廃合されたWebModule の一覧です。代替モジュールを利用してください。

| WebModule name                | 代替          |                           |
|-------------------------------|---------------|---------------------------|
| ByteArray.js                  | DataType.js   | ByteArray.toString -> DataType.array.toString <br />ByteArray.fromString -> DataType.array.fromString() |
| WordArray.js                  | DataType.js   | WordArray.toString -> DataType.array.toString <br />WordArray.fromString -> DataType.array.fromString(, 2) |
| XORShift.js                   | Random.js     | XORShift.random  ->  Random#value(true), Random#values(1,true) |


<a name="Target">
## Target

Target は、WebModule の動作環境についての情報です。

| Target  | 利用可能な実行環境    |
|---------|---------------------|
| B--     | Browser (UI Thread) で利用可能です    |
| -W-     | WebWorkers (Worker Thread) で利用可能です |
| --N     | Node.js で利用可能です          |
| BWN     | これら全ての環境で利用可能です  |


[Target]: #Target
[AudioSpec.js]: https://github.com/uupaa/AudioSpec.js/wiki/AudioSpec
[Base64.js]: https://github.com/uupaa/Base64.js/wiki/Base64
[Browser.js]: https://github.com/uupaa/Browser.js/wiki/Browser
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
[MessagePack.js]: https://github.com/uupaa/MessagePack.js/wiki/MessagePack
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

[Random.js]: https://github.com/uupaa/Random.js/wiki/Random
[DataType.js]: https://github.com/uupaa/DataType.js/wiki/DataType
[Reflection.js]: https://github.com/uupaa/Reflection.js/wiki/Reflection

