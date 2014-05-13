現在提供している WebModule の一覧です。  

まだまだ数は少ないですが、鋭意作成中です
(過去100日でおよそ43個の WebModule が作成されています)。

この表にない WebModule は、 `$ npm search webmodule` で検索することができます。

| WebModule name                | [Target][]    | [State][]     | Function       | Tag |
|-------------------------------|---------------|---------------|----------------|-----|
| [AudioSpec.js][]              | B--           | Stable        | サウンドの可否と利用可能なフォーマットの特定    | Sound, Spec, Detection           |
| [Base64.js][]                 | BWN           | Stable        | Base64 の実装                                   | Codec, Polyfill                  |
| [Browser.js][]                | B--           | Experimental  | ブラウザ, エンジン, 言語, 接続本数の特定        | Spec, Detection                  |
| [ByteArray.js][]              | BWN           | Stable        | UINT8 Array utility                             | Codec, ByteArray, TypedArray     |
| [ClassExtend.js][]            | BWN           | Stable        | クラスベースOOP                                 | OOP, Class                       |
| [Clock.js][]                  | BWN           | Unstable      | 負荷軽減を目的としたベースクロックを提供        | Clock, Timer, Animation          |
| [Clone.js][]                  | BWN           | Experimental  | オブジェクトのクローン                          | StructuredClone                  |
| [Console.js][]                | BWN           | Experimental  | console.log                                     | Polyfill                         |
| [Device.js][]                 | BWN           | Unstable      | デバイスの静的なスペック情報                    | Spec, Device, Detection          |
| [Doubler.js][]                | BWN           | Experimental  | バイナリデータを2倍圧縮(SQLite用)               | Codec                            |
| [Easing.js][]                 | BWN           | Stable        | Easing 関数                                     | Animation                        |
| [ES.js][]                     | BWN           | Unstable      | ES5, ES6 の Polyfill                            | ES5, ES6, Polyfill               |
| [EventListener.js][]          | BWN           | Unstable      | イベントリスナの基本機能                        | EventListener                    |
| [Extend.js][]                 | BWN           | Stable        | ES5に準拠した NativeObject の拡張               | Extend, Mixin, Polyfill          |
| [Foo.js][]                    | BWN           | Stable        | WebModule 学習用                                | WebModule, Example               |
| [Help.js][]                   | B-N           | Stable        | ブラウザと連携したオンラインリファレンス        | OnlineReference                  |
| [HMAC.js][]                   | BWN           | Stable        | HMAC_MD5, HMAC_SHA1                             | HMAC                             |
| [JSON.js][]                   | --N           | Stable        | ツールチェーン用JSON変換機能                    | Tools, JSON                      |
| [Mail.js][]                   | BWN           | Experimental  | メッセージパッシング。疎結合の促進              | MessagePassing                   |
| [Matrix2D.js][]               | BWN           | Stable        | SVG, Canvas 用の2D Matrix                       | Matrix, 2D                       |
| [MessagePack.js][]            | BWN           | Unstable      | MessagePack TypedArray version                  | MessagePack, Codec               |
| [MD5.js][]                    | BWN           | Stable        | MD5                                             | Codec                            |
| [Minify.js][]                 | --N           | Stable        | ClosureCompiler, Minifier, モジュールの結合     | Tools, Compiler, Minifier        |
| [NodeProxy.js][]              | --N           | Experimental  | Node.js 向け XMLHttpRequest 互換機能            | XHR, Polyfill                    |
| [PageVisibilityEvent.js][]    | B--           | Stable        | Page Visibility Event                           | Event, UI, Polyfill              |
| [ParticleBench.js][]          | B--           | Stable        | FPSの測定と、負荷試験用                         | Bench, Worker, TestBed           |
| [Plato.js][]                  | --N           | Stable        | コードカバレッジ, 品質の見える化                | Tools, CodeCoverage              |
| [Proxy.js][]                  | BW-           | Experimental  | XMLHttpRequest wrapper<br />キャッシュプロキシ  | XHR, Polyfill                    |
| [Ruby.js][]                   | BWN           | Experimental  | Array, String, Number のユティリティ機能        | Ruby, Utility                    |
| [SHA1.js][]                   | BWN           | Stable        | SHA1                                            | Codec                            |
| [Sort.js][]                   | BWN           | Stable        | Natソート, ランダムソート                       | Sort                             |
| [Sound.js][]                  | B--           | Incomplete    | モバイル対応のBGM,SE再生機能                    | Sound, SoundSplite               |
| [Spec.js][]                   | BWN           | Stable        | スペック                                        | Spec, Detection                  |
| [Task.js][]                   | BWN           | Stable        | 同期/非同期,並列/直列,待ち合わせ                | Task, Flow, Async                |
| [Test.js][]                   | BWN           | Stable        | 6通りの環境で同時にテスト                       | Test                             |
| [UID.js][]                    | BWN           | Stable        | WebModule 学習用                                | ID, Example                      |
| [URI.js][]                    | BWN           | Stable        | URLの変換と分解,ユティリティ                    | URI, URL, Utility                |
| [UserAgent.js][]              | B--           | Stable        | ユーザエージェントから機種IDを特定              | Browser, Detection               |
| [UTF8.js][]                   | BWN           | Stable        | UTF16とUTF8の相互変換                           | Unicode, UTF8, Codec             |
| [Valid.js][]                  | BWN           | Stable        | Assertion, 型とプロパティをチェック             | Assert, Validator                |
| [Watch.js][]                  | --N           | Stable        | ツールチェーン用のwatch機能                     | Tools                            |
| [WebModule][]                 | BWN           | Stable        | WebModule のひな形を生成                        | WebModule                        |
| [WebWorker.js][]              | B--           | Unstable      | Worker ラッパー                                 | Worker                           |
| [WordArray.js][]              | BWN           | Stable        | Uint16 Array utility                            | Code, Array, TypedArray          |
| [XORShift.js][]               | BWN           | Stable        | 再現性のある乱数を生成                          | Random                           |

<a name="Target">
## Target

Target は、WebModule の動作環境についての情報です。

| Target  | 利用可能な実行環境    |
|---------|---------------------|
| B--     | Browser (UI Thread) で利用可能です    |
| -W-     | WebWorkers (Worker Thread) で利用可能です |
| --N     | Node.js で利用可能です          |
| BWN     | これら全ての環境で利用可能です  |

<a name="State">
## State

State は、WebModule の安定度についての指標です。

<a name="Stable"></a>
<a name="Unstable"></a>
<a name="Experimental"></a>
<a name="Doing"></a>

| State         | 利用可否              | 状態           |
|---------------|-----------------------|----------------|
| Stable        | ◎ (広く利用可能)     | 安定しています |
| Unstable      | ○ (利用可能だが注意) | 定期的なデータの追加や、1ヶ月以内に修正がありました |
| Experimental  | △ (開発者向け)       | 実験的なモジュールです。<br />仕様変更がありえます(おそらくテストも不十分です) |
| Incomplete    | × (利用不能)         | 作成中または不完全な状態です |


[Target]: #Target
[State]: #State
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
[WordArray.js]: https://github.com/uupaa/WordArray.js/wiki/WordArray
[XORShift.js]: https://github.com/uupaa/XORShift.js/wiki/XORShift


