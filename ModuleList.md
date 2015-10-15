Modules written in WebModule format will work in a variety of environments,
There is also a Browser and io.js dedicated module.  
> WebModule フォーマットで書かれたモジュールは様々な環境で動作しますが、
> Browser や io.js 専用のモジュールも存在します。

- Supports
    - **B**: Browser
    - **W**: WebWorkers
    - **I**: io.js (Node.js)
    - **N**: nw.js (node-webkit)

| GitHub name<br />npm name                              | Supports | Function                                |
|--------------------------------------------------------|----------|-----------------------------------------|
| [Base64.js][]             <br>uupaa.base64.js          | BWIN | Base64                                      |
| [Bit.js][]                <br>uupaa.bit.js             | BWIN | Bit split, BitView, popcnt, nlz, ntz, IEEE754 |
| [ChromeTrigger.js][]      <br>uupaa.chrometrigger.js   | B___ | WebIntent. URL reopen in Chrome for Android |
| [Clock.js][]              <br>uupaa.clock.js           | BWIN | Master/Base Clock, Virtual timer            |
| [Color.js][]              <br>uupaa.color.js           | BWIN | Color functions. RGBA, HSLA, HSVA           |
| [Doubler.js][]            <br>uupaa.doubler.js         | BWIN | UTF16 and SQLite Safe packer                |
| [Easing.js][]             <br>uupaa.easing.js          | BWIN | Easing functions                            |
| [ES.js][]                 <br>uupaa.es.js              | BWIN | ES5, ES6, ES7 polyfill, fallback and shims  |
| [EventHandler.js][]       <br>uupaa.eventhandler.js    | BWIN | Geniric Event Handler                       |
| [ForceClick.js][]         <br>uupaa.forceclick.js      | B__N | Disable force click on link navigation      |
| [GamePad.js][]            <br>uupaa.gamepad.js         | B__N | Gamepad API wrapper                         |
| [Hash.js][]               <br>uupaa.hash.js        | BWIN | MD5, SHA1, HMAC, Adler32, xxHash, Murmur, CRC32 |
| [MessagePack.js][]        <br>uupaa.messagepack.js     | BWIN | MessagePack                                 |
| [MP4.js][]                <br>uupaa.mp4.js             | BWIN | MP4 file parse and build                    |
| [PageVisibilityEvent.js][]<br>uupaa.pagevisibilityevent.js | B__N | Page Visibility Event                   |
| [Perf.js][]               <br>uupaa.perf.js            | B__N | Performance monitor                         |
| [PNG.js][]                <br>uupaa.png.js             | BWIN | PNG/APNG decode                             |
| [Random.js][]             <br>uupaa.random.js          | BWIN | Random with seed. possible to reproduce     |
| [ResourceDownloader.js][] <br>uupaa.resourcedownloader.js | BW_N | Parallel Resource downloader             |
| [Spec.js][]               <br>uupaa.spec.js            | BWIN | Browser Detection, Mobile Device Spec       |
| [Sort.js][]               <br>uupaa.sort.js            | BWIN | Sort functions                              |
| [Task.js][]               <br>uupaa.task.js            | BWIN | Sync/Async/Sirial/Pallalel task, Junction   |
| [TextureAtlas.js][]       <br>uupaa.textureatlas.js    | B__N | Create texture atlas                        |
| [Thread.js][]             <br>uupaa.thread.js          | BW_N | Thread, ThreadPool, WebWorker, MessageChannel |
| [TypedArray.js][]         <br>uupaa.typedarray.js      | BWIN | TypedArray and Endian utility               |
| [UserAgent.js][]          <br>uupaa.useragent.js       | BWIN | UserAgent detection                         |
| [URI.js][]                <br>uupaa.uri.js             | BWIN | URL parse and build                         |
| [UTF8.js][]               <br>uupaa.utf8.js            | BWIN | UTF16/UTF8                                  |
| [WebIntent.js][]          <br>uupaa.webintent.js       | B___ | WebIntent, Redirect to Chrome or Android App |
| [WebGLDetector.js][]      <br>uupaa.webgldetector.js   | BWIN | WebGL detection                             |
| [WebPDetector.js][]       <br>uupaa.webpdetector.js    | BWIN | WebP detection                              |
| [ZLib.js][]               <br>uupaa.zlib.js            | BWIN | ZLib                                        |

## find other WebModules

`$ npm search webmodule`


<!--
| WebModule                     | [Target][]    | Function                                        |
|-------------------------------|---------------|-------------------------------------------------|
| [ClassExtend.js][]            | BWN--         | クラスベースOOP                                 |
| [Clone.js][]                  | BWN--         | オブジェクトのクローン                          |
| [DataType.js][]               | BWN--         | DataType conversion                             |
| [DevtoolsDetector.js][]       | B----         | Detect devtools                                 |
| [FPSpec.js][]                 | BWN--         | Spec.js の ガラケー版                           |
| [Matrix2D.js][]               | BWN--         | SVG, Canvas 用の2D Matrix                       |
| [ParticleBench.js][]          | B----         | FPSの測定と、負荷試験用                         |
| [Ruby.js][]                   | BWN--         | Array, String, Number のユティリティ機能        |
| [Salvage.js]                  | ---CT         | Salvage the resources from binary.              |
| [WMAudioUtil.js][]            | B----         | iOS の WebAudio の制限を突破します              |
| [WMCache.js][]                | B----         | Client side temporary storage                   |
| [WMMimeType.js][]             | BWN--         | MimeType                                        |
 -->

[Base64.js]: https://github.com/uupaa/Base64.js/
[Bit.js]: https://github.com/uupaa/Bit.js/
[Clock.js]: https://github.com/uupaa/Clock.js/
[Color.js]: https://github.com/uupaa/Color.js/
[Doubler.js]: https://github.com/uupaa/Doubler.js/
[ForceClick.js]: https://github.com/uupaa/ForceClick.js/
[Easing.js]: https://github.com/uupaa/Easing.js/
[ES.js]: https://github.com/uupaa/ES.js/
[EventHandler.js]: https://github.com/uupaa/EventHandler.js/
[GamePad.js]: https://github.com/uupaa/GamePad.js/
[Hash.js]: https://github.com/uupaa/Hash.js/
[MessagePack.js]: https://github.com/uupaa/MessagePack.js/
[MP4.js]: https://github.com/uupaa/MP4.js/
[Perf.js]: https://github.com/uupaa/Perf.js/
[PNG.js]: https://github.com/uupaa/PNG.js/
[Random.js]: https://github.com/uupaa/Random.js/
[ResourceDownloader.js]: https://github.com/uupaa/ResourceDownloader.js/
[Spec.js]: https://github.com/uupaa/Spec.js/
[Sort.js]: https://github.com/uupaa/Sort.js/
[Task.js]: https://github.com/uupaa/Task.js/
[TextureAtlas.js]: https://github.com/uupaa/TextureAtlas.js/
[Thread.js]: https://github.com/uupaa/Thread.js/
[TypedArray.js]: https://github.com/uupaa/TypedArray.js/
[UserAgent.js]: https://github.com/uupaa/UserAgent.js/
[URI.js]: https://github.com/uupaa/URI.js/
[UTF8.js]: https://github.com/uupaa/UTF8.js/
[WebIntent.js]: https://github.com/uupaa/WebIntent.js/
[WebGLDetector.js]: https://github.com/uupaa/WebGLDetector.js/
[WebPDetector.js]: https://github.com/uupaa/WebPDetector.js/
[ZLib.js]: https://github.com/uupaa/ZLib.js/

[ChromeTrigger.js]: https://github.com/uupaa/ChromeTrigger.js/
[PageVisibilityEvent.js]: https://github.com/uupaa/PageVisibilityEvent.js/


