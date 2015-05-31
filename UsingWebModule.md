このエントリは、Module(= WebModuleで書かれたモジュール)をご自分のモジュールやJavaScriptプログラムから利用する方法について説明します。

- 自作の Module から、他の人が作成した Module を呼びたい
    - [Enviromnet](./Enviromnet) を参考にセットアップを行います
    - [Install](https://github.com/uupaa/WebModule/wiki/Install) と [Setup](./npm-run-scripts#node-webmodulerunsetup) を行います
    - 使用するModule(例: foo.bar.js)を [dependencies に追加](#add-dependencies)します
    - [`npm run sync`](./npm-run-scripts#npm-run-sync) を実行します
    - `node_modules/foo.bar.js/lib/Bar.js を[呼び出して使います](#call-api)

- 自作の JavaScriptコード から 他の人が作成した Module を呼びたい
    - WebModule の開発環境のセットアップは不要です
    - 使用するModule(例: foo.bar.js)を [dependencies に追加](#add-dependencies)します
    - npm update を実行します
    - `node_modules/foo.bar.js/lib/Bar.js を[呼び出して使います](#call-api)



## Add dependencies

利用する Module を package.json の dependencies に追加します(例: foo.bar.js)

```
    "dependencies": {
      "uupaa.hash.js": "",
      "foo.bar.js": ""        <-- 追加
    }
```

利用可能なモジュールの一覧は [WebModuleList](https://github.com/uupaa/WebModule/wiki/ModuleList) にあります。


## Call API

以下では foo.bar.js の Bar.dump 関数を呼び出しています。

```js
<script src="node_modules/foo.bar.js/lib/Bar.js"></script>

require("node_modules/foo.bar.js/lib/Bar.js");

importScripts("node_modules/foo.bar.js/lib/Bar.js");

import { Bar } from "node_modules/foo.bar.js/lib/Bar.js";


Bar.dump();
```


