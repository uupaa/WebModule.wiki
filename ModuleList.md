Modules written in WebModule format will work in a variety of environments,
There is also a Browser and io.js dedicated module.  
> WebModule フォーマットで書かれたモジュールは様々な環境で動作しますが、
> Browser や node.js 専用のモジュールも存在します。

- Supports
    - **B**: Browser
    - **W**: WebWorkers
    - **S**: Node.js (Server Side)
    - **N**: NW.js (App)
    - **E**: Electron (App)

| GitHub name<br />npm name                              | Supports | Function                                |
|--------------------------------------------------------|----------|-----------------------------------------|
| [Base64.js][]             <br>uupaa.base64.js          | BWSNE | Base64                                      |
| [Bit.js][]                <br>uupaa.bit.js             | BWSNE | Bit split, BitView, popcnt, nlz, ntz, IEEE754 |
| [ChromeTrigger.js][]      <br>uupaa.chrometrigger.js   | B____ | WebIntent. URL reopen in Chrome for Android |
| [Cookie.js][]             <br>uupaa.cookie.js          | B__NE | Cookie parse and build                      |
| [ClickToPlay.js][]        <br>uupaa.clicktoplay.js     | B__NE | `<video>`, `<audio>`, WebAudio autoplay restricted |
| [Clock.js][]              <br>uupaa.clock.js           | BWSNE | Master/Base Clock, Virtual timer            |
| [Color.js][]              <br>uupaa.color.js           | BWSNE | Color functions. RGBA, HSLA, HSVA           |
| [Cookie.js][]             <br>uupaa.cookie.js          | B__NE | Cookie parse and build                      |
| [Doubler.js][]            <br>uupaa.doubler.js         | BWSNE | UTF16 and SQLite Safe packer                |
| [Easing.js][]             <br>uupaa.easing.js          | BWSNE | Easing functions                            |
| [ES.js][]                 <br>uupaa.es.js              | BWSNE | ES5, ES6, ES7 polyfill, fallback and shims  |
| [EventHandler.js][]       <br>uupaa.eventhandler.js    | BWSNE | Geniric Event Handler                       |
| [ExpGolomb.js][]          <br>uupaa.expgolomb.js       | BWSNE | Exponential-Golomb coding                   |
| [FileLoader.js][]         <br>uupaa.fileloader.js      | BWSNE | URL/FireReader, blob/ArrayBuffer converter  |
| [FileStore.js][]          <br>uupaa.filestore.js       | B_SNE | FireWriter                                  |
| [ForceClick.js][]         <br>uupaa.forceclick.js      | B____ | Disable force click on link navigation      |
| [GamePad.js][]            <br>uupaa.gamepad.js         | B__?? | Gamepad API wrapper                         |
| [H264.js][]               <br>uupaa.h264.js            | BWSNE | H264(AVC) MPEG2-TS ByteStream, RawStream to NALUnit |
| [H264Profile.js][]        <br>uupaa.h264profile.js     | BWSNE | H264(AVC) Profile and Level detection       |
| [Hash.js][]               <br>uupaa.hash.js            | BWSNE | MD5, SHA1, HMAC, Adler32, xxHash, Murmur, CRC32 |
| [HexDump.js][]            <br>uupaa.hexdump.js         | BWSNE | Hex Dump                                    |
| [M3U8.js][]               <br>uupaa.m3u8.js            | BWSNE | M3U8 parser and builder                     |
| [MessagePack.js][]        <br>uupaa.messagepack.js     | BWSNE | MessagePack                                 |
| [MessagePassing.js][]     <br>uupaa.messagepassing.js  | BWSNE | Lightweight MessagePassing model            |
| [MimeType.js][]           <br>uupaa.mimetype.js        | BWSNE | MimeType detection                          |
| [MP4Builder.js][]         <br>uupaa.mp4builder.js      | BWSNE | MP4 file builder                            |
| [MP4Muxer.js][]           <br>uupaa.mp4muxer.js        | BWSNE | MP4 muxer                                   |
| [MP4Parser.js][]          <br>uupaa.mp4parser.js       | BWSNE | MP4 file parser                             |
| [MP4Probe.js][]           <br>uupaa.mp4probe.js        | BWSNE | Get MP4 diagnostic information              |
| [MPEG2TS.js][]            <br>uupaa.mpeg2ts.js         | BWSNE | MPEG-2 TS demuxer                           |
| [MPEG4ByteStream.js][]    <br>uupaa.mpeg4bytestream.js | BWSNE | MPEG4-10 AVC - Annex B - Byte stream format |
| [NALUnit.js][]            <br>uupaa.nalunit.js         | BWSNE | MPEG4-15 AVC - NAL file format              |
| [PageVisibilityEvent.js][]<br>uupaa.pagevisibilityevent.js | B__NE | Page Visibility Event                   |
| [Perf.js][]               <br>uupaa.perf.js            | B__NE | Performance monitor                         |
| ~~[Postal.js][]~~         <br>uupaa.postal.js          | BWSNE | ~~Message delivery (Observer pattern)~~<br>DEPRECATED<br>see [MessagePassing.js][] |
| [PNG.js][]                <br>uupaa.png.js             | BWSNE | PNG/APNG decoder and renderer               |
| [Random.js][]             <br>uupaa.random.js          | BWSNE | Random with seed. possible to reproduce     |
| [ResourceDownloader.js][] <br>uupaa.resourcedownloader.js | BW_NE | Parallel Resource downloader             |
| [ScreenOrientation.js][]  <br>uupaa.screenorientation.js  | B__NE | Screen orientation handler.              |
| [Sort.js][]               <br>uupaa.sort.js            | BWSNE | Sort functions                              |
| [Spec.js][]               <br>uupaa.spec.js            | BWSNE | Browser Detection, Mobile Device Spec       |
| [Speech.js][]             <br>uupaa.speech.js          | BWSNE | Speech Synthesis and Recognition            |
| [Task.js][]               <br>uupaa.task.js            | BWSNE | Sync/Async/Sirial/Pallalel task, Junction   |
| [TextureAtlas.js][]       <br>uupaa.textureatlas.js    | B__NE | Create texture atlas                        |
| [Thread.js][]             <br>uupaa.thread.js          | BW_NE | Thread, ThreadPool, WebWorker, MessageChannel |
| [TypedArray.js][]         <br>uupaa.typedarray.js      | BWSNE | TypedArray and Endian utility               |
| [UserAgent.js][]          <br>uupaa.useragent.js       | BWSNE | UserAgent detection                         |
| [URI.js][]                <br>uupaa.uri.js             | BWSNE | URL parse and build                         |
| [UTF8.js][]               <br>uupaa.utf8.js            | BWSNE | UTF16/UTF8                                  |
| [WebIntent.js][]          <br>uupaa.webintent.js       | B____ | WebIntent, Redirect to Chrome or Android App |
| [WebGLDetector.js][]      <br>uupaa.webgldetector.js   | BWSNE | WebGL detection                             |
| [WebPDetector.js][]       <br>uupaa.webpdetector.js    | BWSNE | WebP detection                              |
| [ZLib.js][]               <br>uupaa.zlib.js            | BWSNE | ZLib, inflate(unzip)                        |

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

 -->

[Base64.js]: https://github.com/uupaa/Base64.js/
[Bit.js]: https://github.com/uupaa/Bit.js/
[ChromeTrigger.js]: https://github.com/uupaa/ChromeTrigger.js/
[Cookie.js]: https://github.com/uupaa/Cookie.js/
[ClickToPlay.js]: https://github.com/uupaa/ClickToPlay.js/
[Clock.js]: https://github.com/uupaa/Clock.js/
[Color.js]: https://github.com/uupaa/Color.js/
[Cookie.js]: https://github.com/uupaa/Cookie.js/
[Doubler.js]: https://github.com/uupaa/Doubler.js/
[Easing.js]: https://github.com/uupaa/Easing.js/
[ES.js]: https://github.com/uupaa/ES.js/
[EventHandler.js]: https://github.com/uupaa/EventHandler.js/
[ExpGolomb.js]: https://github.com/uupaa/ExpGolomb.js/
[FileLoader.js]: https://github.com/uupaa/FileLoader.js/
[FileStore.js]: https://github.com/uupaa/FileStore.js/
[ForceClick.js]: https://github.com/uupaa/ForceClick.js/
[GamePad.js]: https://github.com/uupaa/GamePad.js/
[H264.js]: https://github.com/uupaa/H264.js/
[H264Profile.js]: https://github.com/uupaa/H264Profile.js/
[Hash.js]: https://github.com/uupaa/Hash.js/
[HexDump.js]: https://github.com/uupaa/HexDump.js/
[M3U8.js]: https://github.com/uupaa/M3U8.js/
[MessagePack.js]: https://github.com/uupaa/MessagePack.js/
[MessagePassing.js]: https://github.com/uupaa/MessagePassing.js/
[MimeType.js]: https://github.com/uupaa/MimeType.js/
[MP4Builder.js]: https://github.com/uupaa/MP4Builder.js/
[MP4Muxer.js]: https://github.com/uupaa/MP4Muxer.js/
[MP4Parser.js]: https://github.com/uupaa/MP4Parser.js/
[MP4Probe.js]: https://github.com/uupaa/MP4Probe.js/
[MPEG2TS.js]: https://github.com/uupaa/MPEG2TS.js/
[MPEG4ByteStream.js]: https://github.com/uupaa/MPEG4ByteStream.js/
[NALUnit.js]: https://github.com/uupaa/NALUnit.js/
[PageVisibilityEvent.js]: https://github.com/uupaa/PageVisibilityEvent.js/
[Perf.js]: https://github.com/uupaa/Perf.js/
[Postal.js]: https://github.com/uupaa/Postal.js/
[PNG.js]: https://github.com/uupaa/PNG.js/
[Random.js]: https://github.com/uupaa/Random.js/
[ResourceDownloader.js]: https://github.com/uupaa/ResourceDownloader.js/
[ScreenOrientation.js]: https://github.com/uupaa/ScreenOrientation.js/
[Sort.js]: https://github.com/uupaa/Sort.js/
[Spec.js]: https://github.com/uupaa/Spec.js/
[Speech.js]: https://github.com/uupaa/Speech.js/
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

