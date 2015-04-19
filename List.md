## サポートしている動作環境と、機能の提供について

WebModule フォーマットで書かれたモジュールは、様々な環境における読み込みと動作の保証がされていますが、Browserに特化したモジュールや Node.jsに特化したモジュールなど、特定の環境でしか機能しないものもあります。

以下は、各モジュールが機能を提供している動作環境についての説明です。

| Support |                                                        |
|---------|---------------------------------------------------------|
| B---    | Browser (UI Thread) 向けに機能を提供しています            |
| -W--    | WebWorkers (Worker Thread) 向けに機能を提供しています     |
| --N-    | Node.js 向けに機能を提供しています                        |
| ---K    | node-webkit 向けに機能を提供しています                    |


## Module List

WebModule フォーマットで作成したモジュールの一覧です。

| Modules                       | Support       | Function                                        |
|-------------------------------|---------------|-------------------------------------------------|
| [Atlas.js][]                  | B--K          | Create texture atlas                            |
| [Clock.js][]                  | BWNK          | Master/Base Clock, Virtual timer                |
| [Codec.js][]                  | BWNK          | UTF8, Base64, Doubler, MessagePack, Zlib(inflate) <br />APNG Decoder, Endian, TypedArray ⇔ String |
| [Doubler.js][]                | BWNK          | UTF16 and SQLite Safe packer                    |
| [Easing.js][]                 | BWNK          | Easing functions                                |
| [Hash.js][]                   | BWNK          | MD5, SHA1, HMAC(MD5, SHA1), Adler32, xxHash, Murmur, CRC32 |
| [MessagePack.js][]            | BWNK          | MessagePack                                     |
| [Perf.js][]                   | B--K          | Performance monitor                             |
| [PNG.js][]                    | BWNK          | PNG/APNG decode                                 |
| [Random.js][]                 | BWNK          | Random with seed. possible to reproduce         |
| [Spec.js][]                   | BWNK          | Browser Detection, Mobile Device Spec           |
| [Task.js][]                   | BWNK          | Sync/Async/Sirial/Pallalel task, Junction       |
| [Thread.js][]                 | BW-K          | Thread, ThreadPool, WebWorker, MessageChannel   |
| [ZLib.js][]                   | BWNK          | ZLib                                            |

### 特殊モジュール

特定の環境に特化したモジュールの一覧です。

| Modules                       | Support       | Function                                        |
|-------------------------------|---------------|-------------------------------------------------|
| [ChromeTrigger.js][]          | B---          | WebIntent, Reopen the web page in Chrome for Android |
| [PageVisibilityEvent.js][]    | B---          | Page Visibility Event                           |


上記の表にない WebModule は `$ npm search webmodule` で検索することができます。


<!--
| WebModule                     | [Target][]    | Function                                        |
|-------------------------------|---------------|-------------------------------------------------|
| [ClassExtend.js][]            | BWN--         | クラスベースOOP                                 |
| [Clone.js][]                  | BWN--         | オブジェクトのクローン                          |
| [DataType.js][]               | BWN--         | DataType conversion                             |
| [DevtoolsDetector.js][]       | B----         | Detect devtools                                 |
| [ES.js][]                     | BWN--         | ES5, ES6 の Polyfill                            |
| [FPSpec.js][]                 | BWN--         | Spec.js の ガラケー版                           |
| [Matrix2D.js][]               | BWN--         | SVG, Canvas 用の2D Matrix                       |
| [ParticleBench.js][]          | B----         | FPSの測定と、負荷試験用                         |
| [Random.js][]                 | BWN--         | 再現性のある乱数生成器                          |
| [Ruby.js][]                   | BWN--         | Array, String, Number のユティリティ機能        |
| [Salvage.js]                  | ---CT         | Salvage the resources from binary.              |
| [Sort.js][]                   | BWN--         | Natソート, ランダムソート                       |
| [WMAudioUtil.js][]            | B----         | iOS の WebAudio の制限を突破します              |
| [WMCache.js][]                | B----         | Client side temporary storage                   |
| [WMEvent.js][]                | BWN--         | DOM EventListener wrapper                       |
| [WMMimeType.js][]             | BWN--         | MimeType                                        |
| [WMURL.js][]                  | BWN--         | URL parse and build                             |
 -->

[Atlas.js]: https://github.com/uupaa/Atlas.js/wiki/
[Clock.js]: https://github.com/uupaa/Clock.js/wiki/
[Codec.js]: https://github.com/uupaa/Codec.js/wiki/
[Doubler.js]: https://github.com/uupaa/Doubler.js/wiki/
[Easing.js]: https://github.com/uupaa/Easing.js/wiki/
[Hash.js]: https://github.com/uupaa/Hash.js/wiki/
[MessagePack.js]: https://github.com/uupaa/MessagePack.js/wiki/
[Random.js]: https://github.com/uupaa/Random.js/wiki/
[Perf.js]: https://github.com/uupaa/Perf.js/wiki/
[PNG.js]: https://github.com/uupaa/PNG.js/wiki/
[Spec.js]: https://github.com/uupaa/Spec.js/wiki/
[Task.js]: https://github.com/uupaa/Task.js/wiki/
[Thread.js]: https://github.com/uupaa/Thread.js/wiki/
[ZLib.js]: https://github.com/uupaa/ZLib.js/wiki/

[ChromeTrigger.js]: https://github.com/uupaa/ChromeTrigger.js/wiki/
[PageVisibilityEvent.js]: https://github.com/uupaa/PageVisibilityEvent.js/wiki/








