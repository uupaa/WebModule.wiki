WebModule や WebModule で書かれたモジュールを利用するには、開発環境のセットアップが必要です。

このエントリでは必要なソフトウェアをインストールする手順について説明します。

## WebModule が必要とするソフトウェアとインストールについて

以下のソフトウェアが必要です。

- Mac OS X 10.9.5 以上

- Xcode の最新版と iOS Simulator (iOS Simulator は Xcode にバンドルされています)

- [Google Chrome Browser](https://www.google.com/chrome/browser/desktop/)

- [JDK](http://www.oracle.com/technetwork/jp/java/javase/downloads/index.html) ver 1.7 以上(または Closure compiler が要求するバージョン) を [インストール](https://gist.github.com/uupaa/3ed43446272fa524fb0b)
    - Closure compiler が JDK に依存しています

- [Homebrew](http://brew.sh/) を [インストール](https://gist.github.com/uupaa/7c28d47e1d948352beab) してください。

- [Node.js](http://nodejs.org/) の v0.12 を [インストール](https://gist.github.com/uupaa/2ccdfa0097ad265f93ac) し、以下のコマンドを実行してください
    - `npm install -g plato`
        - plato は [`npm run score`](./npm-run-scripts#npm-run-score) コマンドで必要です
    - `npm install -g eslint@2.0.0`
        - eslint は [`npm run lint`](./npm-run-scripts#npm-run-lint) コマンドで必要です
    - `npm install -g uupaa.compile.js`
        - [`npm run min`](./npm-run-scripts#npm-run-min) と [`npm run build`](./npm-run-scripts#npm-run-build) コマンドで必要です

### Optional Software

WebModule では、以下のソフトウェアもサポートしています。これらは必要に応じてインストールを行ってください。

- [NW.js](http://nwjs.io/) を [インストール](https://gist.github.com/uupaa/5bf7b9886ab5437b8a71) すると `$ nw test/ nw` コマンドが利用可能になります
- [Electron](https://github.com/atom/electron) をインストールすると `$ npm run el` コマンドが利用可能になります
- `$ brew node-inspector` で node-inspector をインストールすると [`$ npm run noded`](./npm-run-scripts#npm-run-noded) コマンドが利用可能になります

