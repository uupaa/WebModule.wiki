それぞれの環境における特徴点を洗い出したものが以下になります。

| typeof *       | Browser   | Worker    | Node.js   | NW.js     | Electron<br>WebPage | Electron<br>Main |
|----------------|-----------|-----------|-----------|-----------| ----------|-----------|
| window         | object    | -         | -         | object    | object    | -         |
| self           | object    | object    | -         | object    | object    | -         |
| global         | -         | -         | object    | object    | object    | object    |
| GLOBAL         | -         | -         | object    | -         | object    | object    |
| document       | object    | -         | -         | object    | object    | -         |
| WorkerLocation | -         | object    | -         | -         | -         | -         |
| WebView        | -         | -         | -         | -         | function  | -         |
| __dirname      | -         | -         | -         | -         | string    | string    |
| __filename     | -         | -         | -         | -         | string    | string    |


```js
var GLOBAL = GLOBAL || (this || 0).self || global;

(function(global) {

var inNW             = !/native/.test(setTimeout);
var inElectron       = "__dirname" in global && "__filename" in global;
var hasDocument      = "document" in global;

global["IN_ELFRONT"] = inElectron &&  hasDocument; // render process. (frontend)
global["IN_ELMAIN"]  = inElectron && !hasDocument; // main process. (backend)
global["IN_BROWSER"] = !global.global && hasDocument;
global["IN_WORKER"]  = "WorkerLocation" in global;
global["IN_NODE"]    = global.global && !inNW && !inElectron;
global["IN_NW"]      = inNW;

})(GLOBAL);
```
