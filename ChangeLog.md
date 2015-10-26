- [v0.6.0](https://github.com/uupaa/WebModule/compare/d578d13270b5bfc607cca7a6ed21eb5daa547316...98dfe841e6dcdcc96e6f9ce95ac88166e5322b2a)
  - Electron のサポートを開始しました。Electron で true になるグローバル変数 GLOBAL.IN_EL を追加しました
  - GLOBAL.IN_xxx 系のコードを読み解くための[ヒント](https://github.com/uupaa/WebModule/wiki/EnvironmentDetection) を追加しました
  - Electron サポートに伴い、test/ ディレクトリ以下の構成を変更しました

    ```
    ## before (version 0.5.30)
      ▾ test/
        ▾ template/             -> remove
            browser.html        -> rename to test/browser/template/index.html
            node.js             -> rename to test/node/template/index.js
            nw.html             -> rename to test/nw/template/index.html
            nw.package.json     -> rename to test/nw/template/package.json
            worker.js           -> rename to test/browser/template/worker.js
          index.html            -> rename to test/browser/index.html
          node.js               -> rename to test/node/index.js
          nw.html               -> rename to test/nw/index.html
          package.json          -> rename to test/nw/package.json
          testcase.js           -> stay
          wmtools.js            -> stay
          worker.js             -> rename to test/browser/worker.js
    ```

    ```
    ## after (version 0.6.0)
      ▾ test/
        ▾ browser/
          ▸ template/           -> add
            index.html
            worker.js
        ▾ el/
          ▾ template/           -> add
              index.html        -> add
            index.html          -> add
            main.js             -> add
            package.json        -> add
        ▾ node/
          ▾ template/           -> add
              index.js
            index.js
        ▾ nw/
          ▾ template/           -> add
              index.html
            index.html
            package.json
          testcase.js
          wmtools.js
    ```

- [v0.5.25](https://github.com/uupaa/WebModule/tree/5f234b7f6ec5282a5c15462ba3e79f920119ebf8)
  - 名前空間のサポート、グローバル空間へのエクスポート機能を追加しました
    - GLOBAL.WebModule.publish = true; を実行してからモジュール Foo を読み込むと、GLOBAL.WebModule.Foo の他に GLOBAL.Foo が生成されます
    - GLOBAL.WebModule.publish の初期値は false です。

- [v0.5.24](https://github.com/uupaa/WebModule/tree/ef18318fdc376bc73456dc7d644c3bfcdce6e06c)
  - 環境により `npm run sum` で iOS シミュレータが起動しない不具合を修正しました

- [v0.5.23](https://github.com/uupaa/WebModule/tree/8673851d093f56a58692277f1c20c6cf73479040)
  - テストランナーにテスト成功で 🍺 を、失敗で 👻 を表示する機能を追加しました
