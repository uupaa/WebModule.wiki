# [v0.7.7](https://github.com/uupaa/WebModule/compare/75a6b94...cbcffd6)
- fix [#17](https://github.com/uupaa/WebModule/issues/17)

# [v0.7.5](https://github.com/uupaa/WebModule/compare/5edc05c...1e8821c)
- add: `$type(node, "Node")` をサポートしました。 `node` が HTMLElement の場合に true を返します

# [v0.7.3](https://github.com/uupaa/WebModule/compare/fe6a83f5a5eba1bfb3c44e1ba9b64e0373169c7d...e30045356a2c3d0dbded54ff269c68d8afb35360)

- add: `.github` ディレクトリを追加し GitHub template files をサポートしました。
    - `.github/CONTRIBUTING.md`, `.github/CONTRIBUTORS.md`, `.github/ISSUE_TEMPLATE.md`, `.github/PULL_REQUEST_TEMPLATE.md` を追加しています
    - これらのファイルの使い方は、以下のエントリを参照してください
        - [Setting guidelines for repository contributors](https://help.github.com/articles/setting-guidelines-for-repository-contributors/)
        - [Creating an issue template for your repository
](https://help.github.com/articles/creating-an-issue-template-for-your-repository/)
- change: WebModule 以下のプロパティ名の変更を行いました
    - これらの変更は `git clone WebModule` を行い `npm run setup; npm run sync` を実施すると取り込まれます
    - `WebModule.publish` を `WebModule.PUBLISH` に変更しました
    - `WebModule.verify` を `WebModule.VERIFY` に変更しました
    - `WebModule.verbose` を `WebModule.VERBOSE` に変更しました
- add: function moduleClosure の引数を追加し、`WebModule` `VERIFY` そして `VERBOSE` を渡すようにしました
    - これまで `function moduleClosure(global) { ... }`
    - これから `function moduleClosure(global, WebModule, VERIFY, VERBOSE) { ... }`

moduleClosure の引数追加により、 `ver VERIFY ...` と `ver VERBOSE ...` の行は不要になりました。必要に応じて修正を行ってください。

```js
// --- define / local variables ----------------------------
// var VERIFY  = global["WebModule"]["verify"]  || false;
// var VERBOSE = global["WebModule"]["verbose"] || false;
```


# [v0.6.0](https://github.com/uupaa/WebModule/compare/d578d13270b5bfc607cca7a6ed21eb5daa547316...98dfe841e6dcdcc96e6f9ce95ac88166e5322b2a)

- add: Electron のサポートを開始しました。Electron で true になるグローバル変数 GLOBAL.IN_EL を追加しました
- add: GLOBAL.IN_xxx 系のコードを読み解くための[ヒント](https://github.com/uupaa/WebModule/wiki/EnvironmentDetection) を追加しました
- change: Electron サポートに伴い、test/ ディレクトリ以下の構成を変更しました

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

# [v0.5.25](https://github.com/uupaa/WebModule/tree/5f234b7f6ec5282a5c15462ba3e79f920119ebf8)

- add: 名前空間のサポート、グローバル空間へのエクスポート機能を追加しました
    - GLOBAL.WebModule.publish = true; を実行してからモジュール Foo を読み込むと、GLOBAL.WebModule.Foo の他に GLOBAL.Foo が生成されます
    - GLOBAL.WebModule.publish の初期値は false です。
    - v0.7.0 以降では GLOBAL.WebModule.publish は GLOBAL.WebModule.PUBLISH に変更されました

# [v0.5.24](https://github.com/uupaa/WebModule/tree/ef18318fdc376bc73456dc7d644c3bfcdce6e06c)

- fix: `npm run sim` で iOS シミュレータが起動しない事がある不具合を修正しました

# [v0.5.23](https://github.com/uupaa/WebModule/tree/8673851d093f56a58692277f1c20c6cf73479040)

- joy: `npm t` で起動するテストの成功で 🍺 を、失敗で 👻 を表示するようにしました
