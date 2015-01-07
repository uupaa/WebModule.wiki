## サポートしている動作環境について

WebModule は様々な環境で動作する事になっていますが、Browser や Node.js に特化した実装がされている場合や、環境特有の機能を使っている場合は必ずしもその限りではありません。

以下は、各モジュールがサポートしている動作環境についての説明です。

| Support |                                             |
|---------|---------------------------------------------|
| B---    | Browser (UI Thread) で動作します            |
| -W--    | WebWorkers (Worker Thread) で動作します     |
| --N-    | Node.js で動作します                        |
| ---K    | node-webkit で動作します                    |


## 利用可能な Module について

以下は、現在提供している WebModule フォーマットで作成した モジュールの一覧です。

この表にない WebModule は `$ npm search webmodule` で検索することができます。

| Modules                       | Support       | Function                                        |
|-------------------------------|---------------|-------------------------------------------------|
| [Clock.js][]                  | BWNK          | Master/Base Clock, Virtual timer                |
| [Codec.js][]                  | BWNK          | UTF8, Base64, Doubler, MessagePack, Zlib(inflate) <br />Endian, TypedArray ⇔ String |
| [Easing.js][]                 | BWNK          | Easing functions                                |
| [Hash.js][]                   | BWNK          | MD5, SHA1, HMAC-MD5, HMAC-SHA1, Adler32, xxHash |
| [PageVisibilityEvent.js][]    | B---          | Page Visibility Event                           |
| [Spec.js][]                   | BWNK          | Browser Detection, Mobile Device Spec           |
| [Task.js][]                   | BWNK          | Sync/Async/Sirial/Pallalel task, Junction       |
| [Thread.js][]                 | BW--          | Thread, ThreadPool, WebWorker, MessageChannel   |


<!--
| WebModule                     | [Target][]    | Function                                        |
|-------------------------------|---------------|-------------------------------------------------|
| [ChromeTrigger.js][]          | B----         | Chrome for Android でページを開き直す           |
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

[Clock.js]: https://github.com/uupaa/Clock.js/wiki/
[Codec.js]: https://github.com/uupaa/Codec.js/wiki/
[Easing.js]: https://github.com/uupaa/Easing.js/wiki/
[Hash.js]: https://github.com/uupaa/Hash.js/wiki/
[PageVisibilityEvent.js]: https://github.com/uupaa/PageVisibilityEvent.js/wiki/
[Spec.js]: https://github.com/uupaa/Spec.js/wiki/
[Task.js]: https://github.com/uupaa/Task.js/wiki/
[Thread.js]: https://github.com/uupaa/Thread.js/wiki/






