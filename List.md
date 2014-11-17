現在提供している WebModule の一覧です。

この表にない WebModule は、 `$ npm search webmodule` で検索することができます。

| WebModule                     | [Target][]    | Function                                        |
|-------------------------------|---------------|-------------------------------------------------|
| [Base64.js][]                 | BWN--         | Base64 function                                 |
| [ChromeTrigger.js][]          | B----         | Chrome for Android でページを開き直す           |
| [ClassExtend.js][]            | BWN--         | クラスベースOOP                                 |
| [Clone.js][]                  | BWN--         | オブジェクトのクローン                          |
| [Console.js][]                | BWN--         | console.log                                     |
| [DataType.js][]               | BWN--         | DataType conversion                             |
| [DevtoolsDetector.js][]       | B----         | Detect devtools                                 |
| [Doubler.js][]                | BWN--         | バイナリデータを2倍圧縮(SQLite用)               |
| [ES.js][]                     | BWN--         | ES5, ES6 の Polyfill                            |
| [Extend.js][]                 | BWN--         | ES5に準拠した NativeObject の拡張               |
| [FPSpec.js][]                 | BWN--         | Spec.js の ガラケー版                            |
| [HMAC.js][]                   | BWN--         | HMAC_MD5, HMAC_SHA1                             |
| [Help.js][]                   | B-N--         | ブラウザと連携したオンラインリファレンス        |
| [Matrix2D.js][]               | BWN--         | SVG, Canvas 用の2D Matrix                       |
| [Message.js][]                | BWN--         | Message passing                                 |
| [MessagePack.js][]            | BWN--         | MessagePack TypedArray version                  |
| [MD5.js][]                    | BWN--         | MD5                                             |
| [Minify.js][]                 | --NCT         | ClosureCompiler, Minifier, モジュールの結合     |
| [NodeModule.js][]             | ----T         | Node Module Utility                             |
| [PageVisibilityEvent.js][]    | B----         | Page Visibility Event                           |
| [ParticleBench.js][]          | B----         | FPSの測定と、負荷試験用                         |
| [Random.js][]                 | BWN--         | 再現性のある乱数生成器                          |
| [Reflection.js][]             | BWN--         | Reflection API                                  |
| [Plato.js][]                  | ---CT         | コードカバレッジ, 品質の見える化                |
| [Ruby.js][]                   | BWN--         | Array, String, Number のユティリティ機能        |
| [SHA1.js][]                   | BWN--         | SHA1                                            |
| [Salvage.js]                  | ---CT         | Salvage the resources from binary.              |
| [Sort.js][]                   | BWN--         | Natソート, ランダムソート                       |
| [Spec.js][]                   | BWN--         | スペック                                        |
| [Task.js][]                   | BWN--         | 同期/非同期,並列/直列,待ち合わせ                |
| [Test.js][]                   | BWNCT         | Unit test for WebModule                         |
| [UID.js][]                    | BWN--         | WebModule 学習用                                |
| [UTF8.js][]                   | BWN--         | UTF16とUTF8の相互変換                           |
| [Valid.js][]                  | BWN--         | Assertion, 型とプロパティをチェック             |
| [Watch.js][]                  | ---CT         | ツールチェーン用のwatch機能                     |
| [WeakMap.js][]                | BWN--         | ES6::WeakMap implement                          |
| [WebModule][]                 | BWN--         | WebModule のひな形を生成                        |
| [WebModuleUtility.js][]       | ---CT         | WebModule Utility functions                     |
| [WebWorker.js][]              | B----         | Worker wrapper [DEPRECATED]                     |
| [WorkerMessage.js][]          | BW---         | WebWorker + MessageChannel                      |
| [WMAdler32.js][]              | BWN--         | Adler32 function                                |
| [WMAudioUtil.js][]            | B----         | iOS の WebAudio の制限を突破します              |
| [WMBaseTime.js][]             | BWN--         | Timer API wrapper                               |
| [WMCache.js][]                | B----         | Client side temporary storage                   |
| [WMCacheTest.js][]            | B----         | Test asset for WMCache.js                       |
| [WMClock.js][]                | BWN--         | Master Clock                                    |
| [WMEasing.js][]               | BWN--         | Easing functions                                |
| [WMEvent.js][]                | BWN--         | DOM EventListener wrapper                       |
| [WMMimeType.js][]             | BWN--         | MimeType                                        |
| [WMURL.js][]                  | BWN--         | URL parse and build                             |

## Target

WebModule は様々な環境で動作します。

| Target  |                                             |
|---------|---------------------------------------------|
| B----   | `lib/Module.js` を持ち、<br /> Browser (UI Thread) から利用可能です          |
| -W---   | `lib/Module.js` を持ち、<br /> WebWorkers (Worker Thread) から利用可能です   |
| --N--   | `lib/Module.js` を持ち、<br /> Node.js から利用可能です                      |
| ---C-   | `index.js` や `bin/Module.js` を持ち、<br />コマンドラインから利用可能です |
| ----T   | ツールチェーンとしての機能を持ちます              |

## User made WebModules

有志が作成した WebModule 一覧ページへのリンクです

- まだありません


[Target]: #Target
[Base64.js]: https://github.com/uupaa/Base64.js/wiki/Base64
[ChromeTrigger.js]: https://github.com/uupaa/ChromeTrigger.js/wiki/ChromeTrigger
[ClassExtend.js]: https://github.com/uupaa/ClassExtend.js/wiki/ClassExtend
[Clone.js]: https://github.com/uupaa/Clone.js/wiki/Clone
[Console.js]: https://github.com/uupaa/Console.js/wiki/Console
[DataType.js]: https://github.com/uupaa/DataType.js/wiki/DataType
[DevtoolsDetector.js]: https://github.com/uupaa/DevtoolsDetector.js/wiki/DevtoolsDetector
[Doubler.js]: https://github.com/uupaa/Doubler.js/wiki/Doubler
[ES.js]: https://github.com/uupaa/ES.js/wiki/ES
[Extend.js]: https://github.com/uupaa/Extend.js/wiki/Extend
[FPSpec.js]: https://github.com/uupaa/FPSpec.js/wiki/FPSpec
[Help.js]: https://github.com/uupaa/Help.js/wiki/Help
[HMAC.js]: https://github.com/uupaa/HMAC.js/wiki/HMAC
[JSON.js]: https://github.com/uupaa/JSON.js/wiki/JSON
[Matrix2D.js]: https://github.com/uupaa/Matrix2D.js/wiki/Matrix2D
[Message.js]: https://github.com/uupaa/Message.js/wiki/Message
[MessagePack.js]: https://github.com/uupaa/MessagePack.js/wiki/MessagePack
[MD5.js]: https://github.com/uupaa/MD5.js/wiki/MD5
[Minify.js]: https://github.com/uupaa/Minify.js/wiki/Minify
[NodeModule.js]: https://github.com/uupaa/NodeModule.js/wiki/NodeModule
[PageVisibilityEvent.js]: https://github.com/uupaa/PageVisibilityEvent.js/wiki/PageVisibilityEvent
[ParticleBench.js]: https://github.com/uupaa/ParticleBench.js/wiki/ParticleBench
[Plato.js]: https://github.com/uupaa/Plato.js/wiki/Plato
[Random.js]: https://github.com/uupaa/Random.js/wiki/Random
[Reflection.js]: https://github.com/uupaa/Reflection.js/wiki/Reflection
[Ruby.js]: https://github.com/uupaa/Ruby.js/wiki/Ruby
[SHA1.js]: https://github.com/uupaa/SHA1.js/wiki/SHA1
[Salvage.js]: https://github.com/uupaa/Salvage.js/wiki/Salvage
[Sort.js]: https://github.com/uupaa/Sort.js/wiki/Sort
[Spec.js]: https://github.com/uupaa/Spec.js/wiki/Spec
[Task.js]: https://github.com/uupaa/Task.js/wiki/Task
[Test.js]: https://github.com/uupaa/Test.js/wiki/Test
[UID.js]: https://github.com/uupaa/UID.js/wiki/UID
[UTF8.js]: https://github.com/uupaa/UTF8.js/wiki/UTF8
[Valid.js]: https://github.com/uupaa/Valid.js/wiki/Valid
[Watch.js]: https://github.com/uupaa/Watch.js/wiki/Watch
[WeakMap.js]: https://github.com/uupaa/WeakMap.js/wiki/WeakMap
[WebModule]: https://github.com/uupaa/WebModule/wiki/WebModule
[WebModuleUtility.js]: https://github.com/uupaa/WebModuleUtility.js/wiki/WebModuleUtility
[WebWorker.js]: https://github.com/uupaa/WebWorker.js/wiki/WebWorker
[WorkerMessage.js]: https://github.com/uupaa/WorkerMessage.js/wiki/WorkerMessage
[WMAdler32.js]: https://github.com/uupaa/WMAdler32.js/wiki/WMAdler32
[WMAudioUtil.js]: https://github.com/uupaa/WMAudioUtil.js/wiki/WMAudioUtil
[WMBaseTime.js]: https://github.com/uupaa/WMBaseTime.js/wiki/WMBaseTime
[WMCache.js]: https://github.com/uupaa/WMCache.js/wiki/WMCache
[WMCacheTest.js]: https://github.com/uupaa/WMCacheTest.js/wiki/WMCacheTest
[WMClock.js]: https://github.com/uupaa/WMClock.js/wiki/WMClock
[WMEasing.js]: https://github.com/uupaa/WMEasing.js/wiki/WMEasing
[WMEvent.js]: https://github.com/uupaa/WMEvent.js/wiki/WMEvent
[WMMimeType.js]: https://github.com/uupaa/WMMimeType.js/wiki/WMMimeType
[WMURL.js]: https://github.com/uupaa/WMURL.js/wiki/WMURL



