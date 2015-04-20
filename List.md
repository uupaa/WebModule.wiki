## サポートしている動作環境と、機能の提供について

WebModule フォーマットで書かれたモジュールは様々な環境における読み込みと動作の保証がされていますが、Browser や Node.js(io.js) に特化したモジュールなど、特定の環境でしか機能しないものもあります。

## Module List

| Modules                       | Browser | Worker | io.js | nw  | Function                                       |
|-------------------------------|---------|--------|-------|-----|------------------------------------------------|
| [Atlas.js][]                  | YES     |        |       | YES | Create texture atlas                           |
| [Clock.js][]                  | YES     | YES    | YES   | YES | Master/Base Clock, Virtual timer               |
| [Codec.js][]                  | YES     | YES    | YES   | YES | UTF8, Base64, Endian, TypedArray/String        |
| [Doubler.js][]                | YES     | YES    | YES   | YES | UTF16 and SQLite Safe packer                   |
| [Easing.js][]                 | YES     | YES    | YES   | YES | Easing functions                               |
| [Hash.js][]                   | YES     | YES    | YES   | YES | MD5, SHA1, HMAC, Adler32, xxHash, Murmur, CRC32 |
| [MessagePack.js][]            | YES     | YES    | YES   | YES | MessagePack                                    |
| [Perf.js][]                   | YES     |        |       | YES | Performance monitor                            |
| [PNG.js][]                    | YES     | YES    | YES   | YES | PNG/APNG decode                                |
| [Random.js][]                 | YES     | YES    | YES   | YES | Random with seed. possible to reproduce        |
| [Spec.js][]                   | YES     | YES    | YES   | YES | Browser Detection, Mobile Device Spec          |
| [Task.js][]                   | YES     | YES    | YES   | YES | Sync/Async/Sirial/Pallalel task, Junction      |
| [Thread.js][]                 | YES     | YES    |       | YES | Thread, ThreadPool, WebWorker, MessageChannel  |
| [UTF8.js][]                   | YES     | YES    | YES   | YES | UTF16/UTF8                                     |
| [ZLib.js][]                   | YES     | YES    | YES   | YES | ZLib                                           |

以下は、ブラウザ および node-webkit での動作に特化したモジュールです。

| Modules                       | browser | worker | io.js | nw  | Function                                        |
|-------------------------------|---------|--------|-------|-----|-------------------------------------------------|
| [ChromeTrigger.js][]          | YES     |        |       |     | WebIntent, Reopen the web page in Chrome for Android |
| [PageVisibilityEvent.js][]    | YES     |        |       | YES | Page Visibility Event                           |


ここに記載のない WebModule は `$ npm search webmodule` で検索できます。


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
[UTF8.js]: https://github.com/uupaa/UTF8.js/wiki/
[ZLib.js]: https://github.com/uupaa/ZLib.js/wiki/

[ChromeTrigger.js]: https://github.com/uupaa/ChromeTrigger.js/wiki/
[PageVisibilityEvent.js]: https://github.com/uupaa/PageVisibilityEvent.js/wiki/









