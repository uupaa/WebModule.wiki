現在提供している WebModule の一覧です。  

まだまだ数は少ないですが、鋭意作成中です
(過去100日でおよそ43個の WebModule が作成されています)。

この表にない WebModule は、 `$ npm search webmodule` で検索することができます。

| WebModule name    | Type                    | [Target](#Target) | [State](#State)   | Function      |
|-------------------|-------------------------|---------|---------|----------------|
| [AudioSpec.js][]  | Sound, Spec, Detection  | Browser | Stable  | サウンドの可否と利用可能なフォーマットの特定 |
| [Base64.js][]     | Codec, Polyfill         | All     | Stable  | Base64 の実装  |
| [Browser.js][]    | Spec, Detection         | Browser | Experimental | ブラウザ, エンジン, 言語, 接続本数の特定 |
| [ByteArray.js][]  | Codec, ByteArray, TypedArray | All     | Stable  | UINT8 Array utility |
| [ClassExtend.js][] | OOP, Class             | All     | Stable  | クラスベースOOP |
| [Clock.js][]      | Clock, Timer, Animation | All     | Unstable | 負荷軽減を目的としたベースクロックを提供 |
| [Clone.js][]      | StructuredClone         | All     | Experimental | オブジェクトのクローン |
| [Console.js][]    | Polyfill                | Worker  | Experimental | console.log |
| [Device.js][]     | Spec, Device, Detection | All     | Unstable | デバイスの静的なスペック情報 |
| [Doubler.js][]    | Codec                   | All     | Experimental | バイナリデータを2倍圧縮(SQLite用) |
| [Easing.js][]     | Animation               | All     | Stable  | Easing 関数 |
| [ES.js][]         | ES5, ES6, Polyfill      | All     | Unstable | ES5, ES6 の Polyfill |
| [EventListener.js][] | EventListener        | All     | Unstable | イベントリスナの基本機能 |
| [Extend.js][]     | Extend, Mixin, Polyfill | All     | Stable  | ES5に準拠した NativeObject の拡張 |
| [Foo.js][]        | WebModule, Example      | All     | Stable  | WebModule 学習用 |
| [Help.js][]       | OnlineReference         | Browser | Stable  | ブラウザと連携したオンラインリファレンス |
| [HMAC.js][]       | HMAC                    | All     | Stable  | HMAC_MD5, HMAC_SHA1 |
| [JSON.js][]       | Tools, JSON             | Node    | Stable  | ツールチェーン用JSON変換機能 |
| [Mail.js][]       | MessagePassing          | All     | Experimental | メッセージパッシング。疎結合の促進 |
| [Matrix2D.js][]   | Matrix, 2D              | All     | Stable  | SVG, Canvas 用の2D Matrix |
| [MessagePack.js][] | MessagePack, Codec     | All     | Unstable | MessagePack TypedArray version |
| [MD5.js][]        | Codec                   | All     | Stable  | MD5 |
| [Minify.js][]     | Tools, Compiler, Minifier | Node  | Stable  | ClosureCompiler, Minifier, モジュールの結合 |
| [NodeProxy.js][]  | XHR, Polyfill           | Node    | Experimental | Node.js 向け XMLHttpRequest 互換機能 |
| [PageVisibilityEvent.js][] | Event, UI, Polyfill | Browser | Stable  | Page Visibility Event |
| [ParticleBench.js][] | Bench, Worker, TestBed | Browser | Stable | 端末性能(FPS)の測定と、<br />適当な負荷を掛ける機能を提供 |
| [Plato.js][]      | Tools, CodeCoverage     | Node    | Stable  | コードカバレッジ, 品質の見える化 |
| [Proxy.js][]      | XHR, Polyfill           | Browser, Worker | Experimental | XMLHttpRequest wrapper<br />キャッシュプロキシ |
| [Ruby.js][]       | Ruby, Utility           | All     | Experimental | Array, String, Number のユティリティ機能 |
| [SHA1.js][]       | Codec                   | All     | Stable  | SHA1 |
| [Sort.js][]       | Sort                    | All     | Stable  | Natソート, ランダムソート |
| [Sound.js][]      | Sound, SoundSplite, Mobile | Browser | Under Construction | モバイル対応のBGM,SE再生機能 |
| [Spec.js][]       | Spec, Detection         | All     | Stable  | スペック |
| [Task.js][]       | Task, Flow, Async       | All     | Stable  | 同期/非同期,並列/直列,待ち合わせ |
| [Test.js][]       | Test                    | All     | Stable  | 6通りの環境で同時にテスト |
| [UID.js][]        | ID, Example             | All     | Stable  | WebModule 学習用 |
| [URI.js][]        | URI, URL, Utility       | All     | Stable  | URLの変換と分解,ユティリティ |
| [UserAgent.js][]  | Browser, Detection      | Browser | Stable  | ユーザエージェントから機種IDを特定 |
| [UTF8.js][]       | Unicode, UTF8, Codec    | All     | Stable  | UTF16とUTF8の相互変換 |
| [Valid.js][]      | Assert, Validator       | All     | Stable  | Assertion, 型とプロパティをチェック |
| [Watch.js][]      | Tools                   | Node    | Stable  | ツールチェーン用のwatch機能 |
| [WebModule][]     | WebModule               | All     | Stable  | WebModule のひな形を生成 |
| [WebWorker.js][]  | Worker                  | Browser | Unstable | Worker ラッパー |
| [WordArray.js][]  | Code, Array, TypedArray | All     | Stable  | Uint16 Array utility |
| [XORShift.js][]   | Random                  | All     | Stable  | 再現性のある乱数を生成 |

<a name="Target">
## Target

Target は、WebModule の動作環境についてです。

| Target  | 利用可能な実行環境    |
|---------|---------------------|
| Browser | ブラウザで利用可能です    |
| Worker  | WebWorkers で利用可能です |
| Node    | Node.js で利用可能です    |
| All     | 全ての環境で利用可能です  |

<a name="State">
## State

State は、WebModule の安定度についてです。

| State | 利用可否 | 状態 |
|-------|------|--------|
| Stable | ◎ (広く利用可能) | 安定しています |
| Unstable | ○ (利用可能だが注意) | 定期的なデータの追加や、1ヶ月以内に修正がありました |
| Experimental | △ (開発者向け) | 実験的なモジュールです。<br />仕様変更がありえます(おそらくテストも不十分です) |
| Under Construction | × (利用不能) | 作成中です |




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

