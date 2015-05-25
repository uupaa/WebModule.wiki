WebModule や WebModule で書かれたモジュールを利用するには、開発環境のセットアップが必要です。

このエントリでは必要なソフトウェア一式をインストールし、設定を行う手順について説明します。

## WebModule が必要とするソフトウェアとインストールについて

以下のソフトウェアが必要です。

- Mac OS X 10.9.5 以上
- [JDK](http://www.oracle.com/technetwork/jp/java/javase/downloads/index.html) ver 1.7 以上(または Closure compiler が要求するバージョン)
- [Homebrew](http://brew.sh/)
- [Node.js](http://nodejs.org/), npm, io.js の最新版
- [Google Chrome Browser](https://www.google.com/chrome/browser/desktop/)
- Xcode の最新版と iOS Simulator (iOS Simulator は Xcode にバンドルされています)

以下は必須ではありませんが、あると便利なソフトウェアの一覧です。

- [nw.js](http://nwjs.io/) の最新版

## インストールと設定

- JDK を[インストール](https://gist.github.com/uupaa/3ed43446272fa524fb0b)してください
- Homebrew を[インストール](https://gist.github.com/uupaa/7c28d47e1d948352beab)してください
- `$ brew node-inspector` で node-inspector インストール してください
- Node.js, npm, io.js を[インストール](https://gist.github.com/uupaa/2ccdfa0097ad265f93ac)してください
- 幾つかの npm パッケージを[グローバルインストール](https://gist.github.com/uupaa/471231d2d7b7d95d844d)してください
- 必要に応じて nw.js (node-webkit) を[インストール](https://gist.github.com/uupaa/5bf7b9886ab5437b8a71) してください。

## ローカル開発環境の構築

WebModule リポジトリをローカルにコピーします。  
(ここでは ~/workspace 以下に環境を構築します。異なる場合は、随時読み替えてください)

```sh
$ mkdir ~/workspace
$ cd workspace
$ git clone git@github.com:uupaa/WebModule.git
```

```
$ tree .. -d

~/workspace
    └── WebModule
           ├...
           └...
```
