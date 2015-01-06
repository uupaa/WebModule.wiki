WebModule は version 0.3.0 から node-webkit もサポートしています。

## インストール   

[node-webkit](https://github.com/rogerwang/node-webkit#downloads) の Mac OS 64bit版をダウンロードし適当なディレクトリに展開します(ここでは例として ~/workspace 以下に node-webkit という名前で展開します)。

シェルの設定ファイル(.zshrc など)に、node-webkit のパスの alias を登録しておきます。

```sh
alias nw="~/workspace/node-webkit/node-webkit.app/Contents/MacOS/node-webkit"
```

WebModule のルートディレクトリに移動し、`$ nw test` コマンドを実行すると、node-webkit が起動しテストを実行します。

```sh
$ cd ~/workspace/MyExample.js
$ nw test
```



