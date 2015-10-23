それぞれの環境における特徴点を洗い出したものが以下になります。

| typeof *       | Browser   | Worker    | Node      | NW.js     | Electron<br>render | Electron<br>main |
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
| setTimeout + "" | native   | native    | custom    | native    | native    | native    |


```js
var GLOBAL = GLOBAL || (this || 0).self || global;

(function(global) {

var inElectron         = "__dirname" in global && "__filename" in global;
var inWorker           = "WorkerLocation" in global;
var hasGlobal          = !!global.global;
var hasDocument        = "document" in global;
var hasCustomTimer     = !/native/.test(setTimeout);

global["IN_EL"]        =  inElectron;                 // electron
global["IN_EL_RENDER"] =  inElectron &&  hasDocument; // electron render process. (frontend)
global["IN_EL_MAIN"]   =  inElectron && !hasDocument; // electron main process. (backend)
global["IN_EL"]        =  inElectron;                 // electron
global["IN_EL_RENDER"] =  inElectron &&  hasDocument; // electron render process. (frontend)
global["IN_EL_MAIN"]   =  inElectron && !hasDocument; // electron main process. (backend)
global["IN_BROWSER"]   = !inElectron &&  hasDocument    && !hasGlobal;
global["IN_WORKER"]    = !inElectron && !hasDocument    && !hasGlobal && inWorker;
global["IN_NODE"]      = !inElectron &&  hasCustomTimer &&  hasGlobal;
global["IN_NW"]        = !inElectron && !hasCustomTimer &&  hasGlobal;

})(GLOBAL);
```


