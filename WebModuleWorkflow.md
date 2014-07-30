## WebModule を使ったモジュール開発のワークフローについて

[WebModule][] を使ったモジュール開発のワークフローについて簡単に流れを説明します。

ここでは例として ~/WebModuleDir 以下に WebModule をクローンし、MyWebModule.js という名前のモジュールを作成する流れを説明します。  

(スクリーンショットのところどころが Foo.js になっていますが、MyWebModule.js に読み替えてください)

1. [WebModule をローカルにクローンします](#install_webmodule)
    ```sh
    $ git clone https://github.com/uupaa/WebModule.git
    $ cd WebModule
    $ npm install
    $ cd ..
    ```

2. [MyWebModule.js リポジトリを github.com に作成します](#create_foo_repository)
    ```sh
    $ git clone https://github.com/uupaa/MyWebModule.js.git
    ```

3. [WebModule/clone で MyWebModule.js を生成します](#clone_webmodule)
    ```sh
    $ node ../WebModule/clone GITHUB-USER-NAME
    ```

4. [package.json を書き換えます](#edit_package)
    - [ビルド対象のファイルを指定します](#set_build_target)
    - [外部モジュールを追加します](#add_dependency_modules)
    ```sh
    $ edit edit package.json
    ```

5. [必要な外部モジュールをインストールします](#install_dependency_modules)
    ```sh
    $ npm install -g plato
    $ npm install -g uupaa.compile.js
    $ npm install
    ```

6. [MyWebModule.js モジュールを実装します](#impl_mywebmodule)
    ```sh
    $ edit ./lib/MyWebModule.js
    ```

7. [MyWebModule.js モジュールのテストコードを記述します](#impl_test_code)
    ```sh
    $ edit ./test/test.js
    ```

8. [ビルドします](#make_a_build)
    ```sh
    $ npm run build
    ```

9. [テストします](#do_test)
    - 初めてテストする場合は、`$ npm run test-page` コマンドを実行してください

    ```sh
    $ npm run test-page
    $ npm run test
    ```

11. [モジュールの品質をチェックします](#validate_code_qualities)
    ```sh
    $ npm run lint
    ```

12. [ドキュメントを記述します](#write_documents)
    ```sh
    https://github.com/uupaa/MyWebModule.js/wiki/MyWebModule
    ```

13. [モジュールを npm に公開します](#npm_publish)
    ```sh
    $ npm publish
    ```

14. [モジュールの修正と更新について](#update_module)



<a name="install_webmodule">
## WebModule の実行環境をインストールします

~/WebModuleDir/ 以下に WebModule をクローンします。

```sh
$ cd ~/WebModuleDir
$ git clone https://github.com/uupaa/WebModule.git
$ cd WebModule
$ npm install
$ cd ..
```

```sh
$ tree

.
└── WebModule/
    ├── bin/                 コマンドラインから直接実行可能なファイルを設置します
    ├── lib/                 WebModule のソースコードを格納します
    ├── lint/                Plato が生成するファイルを格納します
    ├── node_modules/        npm install でローカルにインストールした依存モジュールです
    ├── release/             npm run build で生成したコンパイル後のファイルを格納します
    ├── test/                テスト用です
    ├── .gitignore           git に無視してほしいファイルを列挙します
    ├── .npmignore           npm に無視してほしいファイルを列挙します
    ├── .jshintrc            JSHint の設定ファイルです
    ├── .travis.yml          Travis-CI の設定ファイルです
    ├── index.js             メインファイルの雛形です
    ├── LICENSE              ライセンスの雛形です
    ├── package.json         package.json の雛形です
    ├── MODULE_README.md     READMEの雛形です
    ├── README.md            WebModule 本体の README です
    ├── clone*               WebModule をベースとした開発を開始するためのコマンドです
    └── misc*                ユーティリティコマンドです                
   
```

<a name="create_foo_repository">
## MyWebModule.js リポジトリを作成します

GitHub で MyWebModule.js リポジトリを作成しクローンします。  
モジュールの命名規則については[WebModule のモジュール名について
](https://github.com/uupaa/WebModule/wiki/ModuleName)を参照してください。

- ![](http://gyazo.com/317ebba0237932f40488a8c0ff030eed.png)
- ![](http://gyazo.com/439266a44a7a9103388f783bf49f3b42.png)
- ![](http://gyazo.com/49c8008217219172ad3dfd610fccccf3.png)

```sh
$ git clone https://github.com/uupaa/MyWebModule.js.git
```

```sh
$ tree

.
├── MyWebModule.js
│  ├── LICENSE
│  └── README.md
│
└── WebModule/
    ├── bin/
    ├── lib/
    ├── lint/
    └── test/
    ├── (略)
    ├── clone*
    └── misc*
```


## clone

MyWebModule.js に移動し `node ../WebModule/clone GITHUB-USER-NAME` を実行することで、  
MyWebModule.js ディレクトリ以下に雛形を作成します。

clone コマンドは、既存のファイル(LICENSE, README.md) について、上書きするかどうかを尋ねる場合があります。  
よくわからない場合は y を押してください。

```sh
$ cd MyWebModule.js
$ node ../WebModule/clone GITHUB-USER-NAME

> mkdir:     ~/WebModuleDir/MyWebModule.js/lib/
> clone:     ~/WebModuleDir/MyWebModule.js/lib/MyWebModule.js
> mkdir:     ~/WebModuleDir/MyWebModule.js/lint/
> mkdir:     ~/WebModuleDir/MyWebModule.js/lint/plato/
> clone:     ~/WebModuleDir/MyWebModule.js/lint/plato/README.md
> mkdir:     ~/WebModuleDir/MyWebModule.js/release/
> clone:     ~/WebModuleDir/MyWebModule.js/release/README.md
> mkdir:     ~/WebModuleDir/MyWebModule.js/test/
> clone:     ~/WebModuleDir/MyWebModule.js/test/index.html
> clone:     ~/WebModuleDir/MyWebModule.js/test/index.node.js
> clone:     ~/WebModuleDir/MyWebModule.js/test/test.js
> clone:     ~/WebModuleDir/MyWebModule.js/.gitignore
> clone:     ~/WebModuleDir/MyWebModule.js/.jshintrc
> clone:     ~/WebModuleDir/MyWebModule.js/.npmignore
> clone:     ~/WebModuleDir/MyWebModule.js/.travis.yml
> clone:     ~/WebModuleDir/MyWebModule.js/index.js
> clone:     ~/WebModuleDir/MyWebModule.js/package.json
> exists:    ~/WebModuleDir/MyWebModule.js/LICENSE - overwrite it? (y/n): y
> overwrite: ~/WebModuleDir/MyWebModule.js/LICENSE
> exists:    ~/WebModuleDir/MyWebModule.js/README.md - overwrite it? (y/n): y
> overwrite: ~/WebModuleDir/MyWebModule.js/README.md
```

```sh
$ tree

.
├── MyWebModule.js
│  ├── bin/
│  ├── lib/
│  │  └── MyWebModule.js       <- モジュールのソースコードです
│  ├── lint/
│  │  └── plato/               <- npm run lint  が生成するファイルを格納するディレクトリです
│  ├── release/                 <- npm run build が生成するファイルを格納するディレクトリです
│  ├── test/                    <- npm run test  で実行するファイルを格納するディレクトリです
│  │  ├── index.html           <- テストページです。Browser と WebWorkers のテストで必要です
│  │  ├── index.node.js        <- テスト用のJavaScriptです。Node.js のテストで必要です
│  │  └── test.js              <- テストロジックを記述するファイルです
│  ├── .gitignore
│  ├── .npmignore
│  ├── .jshintrc
│  ├── .travis.yml
│  ├── index.js                 <- require("MyWebModule.js") で読み込まれるファイルです
│  ├── package.json             <- npm の設定ファイルです
│  ├── LICENSE
│  └── README.md
│
└── WebModule/
    ├── bin/
    ├── lib/
    ├── lint/
    └── test/
    ├── (略)
    ├── clone*
    └── misc*
```


<a name="edit_package">
## package.json を書き換えます
package.json の name, version, description, keywords, author を修正します。

[モジュールの情報を書き換える](https://github.com/uupaa/WebModule/wiki/package.json#%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%81%AE%E6%83%85%E5%A0%B1%E3%82%92%E6%9B%B8%E3%81%8D%E6%8F%9B%E3%81%88%E3%82%8B)
を参照してください。


<a name="set_build_target">
### ビルド対象のファイルを指定します
package.json の `build` に MyWebModule.js をビルドするために必要な JavaScript コードのパスを指定します。

[ビルドに必要な情報を追加する](https://github.com/uupaa/WebModule/wiki/package.json#%E3%83%93%E3%83%AB%E3%83%89%E3%81%AB%E5%BF%85%E8%A6%81%E3%81%AA%E6%83%85%E5%A0%B1%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)
を参照してください。


<a name="add_dependency_modules">
### 外部モジュールを追加します

package.json の dependencies に必要な外部モジュールを追加します。  
(外部モジュールを利用しない場合はこの作業は不要です)

[依存する外部モジュールを dependencies と devDependencies に追加する](https://github.com/uupaa/WebModule/wiki/package.json#%E4%BE%9D%E5%AD%98%E3%81%99%E3%82%8B%E5%A4%96%E9%83%A8%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%82%92-dependencies-%E3%81%A8-devdependencies-%E3%81%AB%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)
を参照してください。


<a name="install_dependency_modules">
## 必要な外部モジュールをインストールします

MyWebModule.js のテストと実行に必要な npm モジュールをインストールします。

```sh
$ npm install

> npm http GET https://registry.npmjs.org/uupaa.valid.js
> npm http GET https://registry.npmjs.org/uupaa.console.js
> npm http GET https://registry.npmjs.org/uupaa.test.js
> npm http GET https://registry.npmjs.org/uupaa.help.js
> npm http GET https://registry.npmjs.org/uupaa.watch.js
> npm http GET https://registry.npmjs.org/uupaa.plato.js
> npm http GET https://registry.npmjs.org/uupaa.minify.js
> npm http GET https://registry.npmjs.org/uupaa.task.js
```


<a name="impl_mywebmodule">
## MyWebModule.js モジュールを実装します

./lib/MyWebModule.js を実装します。  
(とりあえずは何も変更せず、そのままにします)

要点は、

- テストが可能なように実装します
- 1 モジュールに 1 クラスが基本です
    - 適切なボリューム(200〜300行程度に)モジュールを分割することも検討して下さい
    - 2 つ以上のクラスを公開する事も可能ですが避けてください
- [repositories][] にある WebModule をベースにしたモジュール(例: [Task.js][] など)を参考にしてください



<a name="impl_test_code">
## MyWebModule.js モジュールのテストコードを記述します

テストコードを ./test/test.js に記述します。

- テストには、[Test.js][] と [Task.js][] を使用しています
- テストコードの書き方は、 [repositories][] にある WebModule をベースにしたモジュール(例: [Task.js][] )を参考にしてください

```js
new Test().add([
        testMyWebModule,
    ]).run(function(err, test) { // Browser, Node.js でテストします
        if (1) {
            err || test.worker(function(err, test) { // WebWorkers でテストします
                if (!err && typeof Zzz_ !== "undefined") {
                    var name = Test.swap(Zzz, Zzz_); // MyWebModule.js と MyWebModule.min.js の名前空間を入れ替えます

                    new Test(test).run(function(err, test) { // MyWebModule.min.js でテストを実行します
                        Test.undo(name);
                    });
                }
            });
        }
    });

// テスト項目です。
function testMyWebModule(next) {
    if (1) {
        console.log("testMyWebModule ok");
        next && next.pass();
    } else {
        console.error("testMyWebModule ng");
        next && next.miss();
    }
}
```


<a name="make_a_build">
## ビルドします

`npm run build` を実行すると ./release/MyWebModule.min.js を生成します。

- ビルドに失敗した場合は、中間ファイル(./release/.Minify.tmp.js) を確認してください
- ビルドには [Minify.js][] と [Compile.js][] を利用しています
- `npm run build` 以外にも、`npm build-simple` や `npm build-release` が利用可能です。  
  package.json の `scripts` を参照してください

```js
  "scripts": {
    "watch":        "node node_modules/uupaa.watch.js --verbose --action build",
    "build":        "node node_modules/uupaa.minify.js --verbose --strict --keep --pretty",
    "build-simple": "node node_modules/uupaa.minify.js --verbose --strict --keep --pretty --nowrap --simple",
    "build-release":"node node_modules/uupaa.minify.js --verbose --strict --module",
    "test":         "npm run test-node; npm run test-browser",
    "test-node":    "NODE_ENV=production NODE_PATH=lib node --harmony test/index.node.js",
    "test-browser": "open test/index.html",
    "lint":         "node node_modules/uupaa.plato.js; open lint/plato/index.html"
  },
  "x-build": {
    "inputs":       ["lib/MyWebModule.js"],
    "output":       "lib/MyWebModule.min.js"
  },
```


<a name="do_test">
## テストします

`npm run test` でテストが始まります。

まずは、 ./test/index.node.js によるNode.js のテストが走り、成功で ./test/index.html を使ったブラウザのテストが始まります。

- テストは ./lib/MyWebModule.js に対して node →browser →worker の順番で行い、./release/MyWebModule.min.js に対しても同様にテストします
- worker のテストを一時的に OFF にするには ./test/test.js の `if (1)` を `if (0)` にします

```js
new Test().add([
        testMyWebModule,
    ]).run(function(err, test) {
        if (1) { // ← ここを if (0) { にします
            err || test.worker(function(err, test) {
                if (!err && typeof Zzz_ !== "undefined") {
                    var name = Test.swap(Zzz, Zzz_);

                    new Test(test).run(function(err, test) {
                        Test.undo(name);
                    });
                }
            });
        }
    });
```

- テスト成功でブラウザの画面が緑に、失敗で赤くなります
- [Closure Compiler][] による MyWebModule.min.js のコンパイルに失敗している場合も赤くなります
- Closure Compiler の ADVANCED_OPTIMIZATIONS MODE で、重要な識別子やプロパティがリネームされている可能性があります
    - MyWebModule.min.js を DevTools 上で開き、Minify されているコードを展開(`{ }`をクリック)します
    - ![](http://gyazo.com/c089eb02d3fad1bae83d28fe69b69a63.png)
- リネームされたくない名前やプロパティは `global.MyWebModule.hoge = 1;` ではなく `global["MyWebModule"]["hoge"] = 1;` として保護してください。



<a name="validate_code_qualities">
## モジュールの品質をチェックします

`npm run lint` を実行すると、[JSHint][] による静的解析と、[Plato][] によるテストが行われ、結果をブラウザに表示します

![](http://gyazo.com/cf9fa5f8746e9045edecd989d43669bf.png)

- lint erros をゼロにし、Average Maintainability は65点以上を目指して下さい。60点以下は赤点です
- JSHint のチェックを緩和するには、 [.jshintrc](https://github.com/uupaa/MyWebModule.js/blob/master/.jshintrc) を修正してください
- 問題が発覚した場合は、 `npm run build` → `npm run test` →`npm run lint` を繰り返し、動作をチェックしつつ修正します



<a name="write_documents">
## ドキュメントを記述します

GitHub/Wiki に Markdown でドキュメントを記述します。

`open test/index.html` でブラウザを開き DevTools のコンソールで `MyWebModule.help` ENTER とタイプします。

表示されたリンクから、 `Reference:` のリンクをクリックすると、GitHub の MyWebModule.js の wiki ページが生成されます。  
(スクリーンショットでは GitHub wiki page: となっている部分です)

![](http://gyazo.com/ae380649c0baa1bb3a4a253806d3102d.png)

生成された wikiページに、まずは API の説明を簡単に記述してください。


```markdown
    # MyWebModule.js

    MyWebModule.js は、WebModule の機能を説明するためのダミーライブラリです。

    <a id="wiki-MyWebModule" name="MyWebModule">
    ## MyWebModule

    new MyWebModule(value:Number) は、MyWebModule クラスのインスタンスを生成します。  
    value には数値を指定します。

    ```js
    function MyWebModule(value) { // @arg Number: the valud.
                                  // @help: MyWebModule
        this._value = value;
    }
    ```


    <a id="wiki-MyWebModule.prototype.value" name="MyWebModule.prototype.value">
    ## MyWebModule.prototype.value

    MyWebModule#value():Number は、[MyWebModule](#MyWebModule) で渡された value を返します。

    ```js
    function MyWebModule() { // @ret Number:
                             // @help: MyWebModule#value
        return this._value;
    }
    ```

    <a id="wiki-MyWebModule.prototype.isNumber" name="MyWebModule.prototype.isNumber">
    ## MyWebModule.prototype.isNumber

    MyWebModule#isNumber():Boolean は、[MyWebModule](#MyWebModule) で渡された value が Number 型なら true を返します。

    ```js
    function MyWebModule() { // @ret Boolean:
                             // @help: MyWebModule#isNumber
        return typeof this._value === "number";
    }
    ```

    <a id="wiki-MyWebModule.prototype.isInteger" name="MyWebModule.prototype.isInteger">
    ## MyWebModule.prototype.isInteger

    MyWebModule#isInteger():Boolean は、[MyWebModule](#MyWebModule) で渡された value が Number 型で端数を持たない場合に true を返します。

    ```js
    function MyWebModule() { // @ret Boolean:
                             // @help: MyWebModule#isInteger
        return typeof this._value === "number" &&
               Math.floor(this._value) === this._value;
    }
    ```

```


### リンクが機能しない場合は

[オンラインリファレンスがうまく機能しない場合](https://github.com/uupaa/Help.js/wiki/OnlineReferenceDoesNotWork) を参照してください。


<a name="npm_publish">
## モジュールを npm に公開します

コードが公開可能なクオリティに達した事を確認し、`git add .`, `git commit`, `git push` で、 npm に公開します。

```sh
$ git add .
$ git status

> # On branch master
> # Changes to be committed:
> #   (use "git reset HEAD <file>..." to unstage)
> #
> #    new file:   .gitignore
> #    new file:   .jshintrc
> #    new file:   .npmignore
> #    new file:   LICENSE
> #    modified:   README.md
> #    new file:   index.js
> #    new file:   lib/MyWebModule.js
> #    new file:   package.json
> #    new file:   test/index.html
> #    new file:   test/index.node.js
> #    new file:   test/test.js

$ git commit -m "first revision"
$ git push
```

```sh
$ npm publish
```


<a name="update_module">
## モジュールの修正と更新について

npm publish 後に ./lib/MyWebModule.js を修正した場合は、package.json の version も忘れずに修正します。

version は、Major.Minor.Patch バージョンで構成されています。

- bugfix など軽微な修正の場合は、Patch を +1 します。
- API の動作変更など、下位互換性がなくなる修正の場合は、Major を +1 します

package.json の version を修正せずに、再度 npm publish するとエラーになります。

npm パッケージ名は全て小文字で `github-username.mywebmodule.js` のように指定します。


[WebModule]: https://github.com/uupaa/WebModule/wiki/WebModule
[WebModuleCodePattern]: https://github.com/uupaa/WebModule/wiki/WebModuleCodePattern
[Foo.js]: https://github.com/uupaa/Foo.js
[Test.js]: https://github.com/uupaa/Test.js
[Task.js/wiki]: https://github.com/uupaa/Task.js/wiki/Task
[Task.js]: https://github.com/uupaa/Task.js
[repositories]: https://github.com/uupaa?tab=repositories
[Help.js]: https://github.com/uupaa/Help.js
[Minify.js]: https://github.com/uupaa/Minify.js
[Compiler.js]: https://github.com/uupaa/Minify.js
[Closure Compiler]: https://developers.google.com/closure/compiler/
[JSHint]: https://www.google.co.jp/search?q=JSHint
[Plato]: https://github.com/es-analysis/plato
[CommonJS]: https://www.google.co.jp/search?q=CommonJS
[AMD]: https://www.google.co.jp/search?q=AMD+module
[JavaDoc]: http://en.wikipedia.org/wiki/Javadoc
[JSDoc]: http://usejsdoc.org/