このエントリでは、
[WebModule][] version 0.3.x 以上におけるモジュールの開発と利用する際のワークフローについて説明します。
( [English Version](https://github.com/uupaa/WebModule/wiki/Workflow) )。

0.3.0 以前の古いフォーマットでモジュールを作成している場合は更新が必要です。
[マイグレーション](https://github.com/uupaa/WebModule/wiki/node-webkit#migration)を参照してください。


WebModule を作成する方は以下のエントリを参照してください。
WebModule を作成せず、部品として利用したい方は、[using WebModule](./UsingWebModule) を参照してください。


## WebModule で書かれたモジュールの作成手順の概要

1. WebModule とツール一式をローカルにインストールし、[セットアップ](./Setup)を行います。
2. GitHub 上でモジュールのリポジトリを作成しローカルにリポジトリをクローンします
3. 実装とテストを行います
4. 作成したモジュールを GitHub と npm に登録します。依存関係などの情報は設定ファイル(package.json)に記述します
5. WebModule は package.json に書かれた情報を元にモジュールの依存関係などを自動的に解決します


GitHub/MyExample.js リポジトリを ~/workspace 以下にクローンし、
肉付けとテストを行い、npm に公開するまでの流れを例に説明していきます。

途中で問題が発生したり手が止まってしまった場合は、[トラブルシュート](https://gist.github.com/uupaa/25ea1270f7a37b7e4b2b) や
[npm run xxx コマンドの使い方](./run-scripts) を参考にしてください。


### Setup a WebModule

最初に [セットアップ](./Setup) を行ってください。

また、uupaa/WebModule を ~/workspace にクローンしてください。

```sh
$ mkdir ~/workspace
$ cd workspace
$ git clone git@github.com:uupaa/WebModule.git
```

### Create a new repository on GitHub.com

GitHub で MyExample.js を作成し、~/workspace 以下に WebModule, MyExample.js を設置します。

1. MyExample.js リポジトリを GitHub に作成します
    - [Creating a new repository](https://help.github.com/articles/creating-a-new-repository/) を参考にしてください
        - (1) ユーザアカウントを選択します
        - (2) WebModule 名を入力します。 [命名規則](./ModuleName)を参考にしてください
        - (3) Description を適当に入力します
        - (4) Initialize this repository with a README をチェックし、ライセンスを選択します。お勧めは MIT ライセンスです
        - (5) ボタンをクリックしてリポジトリを作成します

        ```
        Owner                    Repository name
        +-------------------+   +-------------------+
        | your account  (1) | / | MyExample.js  (2) |
        +-------------------+   +-------------------+

        Description (optional)
        +------------------------------------------------+
        | my first webmodule  (3)                        |
        +------------------------------------------------+

        [x] Public

        [x] Initialize this repository with a README  (4)
        +----------------------+  |  +---------------------------------+
        |                      |  |  | Add a license: MIT License  (4) |
        +----------------------+  |  +---------------------------------+

        +------------------------+
        | Create repository  (5) |
        +------------------------+
        ```

2.  GitHub 上で作成した MyExample.js リポジトリを ~/workspace 以下にクローンします。

    ```sh
    > cd ~/workspace

    $ git clone git@github.com:uupaa/MyExample.js.git
                               ~~~~~
                               ここにはご自分の GitHub ユーザ名を入力してください。
    ```

3. クローンが終わったら MyExample.js ディレクトリに移動してください

    ```sh
    $ cd MyExample.js
    ```

4. ここまでの作業を行うとこのようなディレクトリ構造になっているはずです

    ```
    $ tree .. -d

    ~/workspace
        ├── MyExample.js
        └── WebModule
               ├...
               └...
    ```

5. node-webkit (nw.js) を使う方は、node-webkit の設置も行ってください

    ```
    $ tree .. -d

    ~/workspace
        ├── MyExample.js
        ├── WebModule
        └── node-webkit (または nw)
    ```

### Copy WebModule tools and setting files.

`npm run setup` コマンドを実行し、MyExample.js に必要なファイルをコピーします

```sh
$ cd ~/workspace/MyExample.js

$ node ../WebModule/run/setup

>   - repositoryFullName: MyExample.js
>   - repositoryName:     MyExample
>   - copy source dir:    ~/workspace/WebModule/
>   - copy target dir:    ~/workspace/MyExample.js/
>
>   clone:     ~/workspace/MyExample.js/lint/plato/README.md
>   clone:     ~/workspace/MyExample.js/release/README.md
>   clone:     ~/workspace/MyExample.js/.gitignore
>   clone:     ~/workspace/MyExample.js/.jshintrc
>   clone:     ~/workspace/MyExample.js/.npmignore
>   clone:     ~/workspace/MyExample.js/.travis.yml
>   clone:     ~/workspace/MyExample.js/index.js
>   clone:     ~/workspace/MyExample.js/lib/MyExample.js
>   clone:     ~/workspace/MyExample.js/test/testcase.js
>   clone:     ~/workspace/MyExample.js/test/template/
>                                       :
>                                       :
>   clone:     ~/workspace/MyExample.js/package.json
>   exists:    ~/workspace/MyExample.js/README.md - overwrite it? (y/n): y
>   overwrite: ~/workspace/MyExample.js/README.md
>
>   done.
>
>   Available next actions,
>   `$ npm run`        # dump WebModule commands
>   `$ npm start`      # start local httpd server
>   `$ npm run sync`   # sync scripts, install/update node modules, create test pages and minify
>   `$ npm t`          # do test
```

`npm run setup` は ~/workspace/WebModue/* 以下に存在する雛形を必要に応じて MyExample.js/* にコピー/上書きを行うコマンドです。
このコマンドは何度でも実行が可能で、モジュールのセットアップを最初からやり直す事も可能です。


次に `npm run sync` コマンドを実行してください。

```sh
$ npm run sync

>   uupaa.myexample.js@0.0.0 sync /Users/obara.takao/workspace/MyExample.js
>   node ../WebModule/run/sync.js; npm update; node ../WebModule/run/page.js
>
>   - repositoryFullName:  MyExample.js
>   - repositoryName:      MyExample
>   - copy source dir:     /Users/obara.takao/workspace/WebModule/
>   - copy target dir:     /Users/obara.takao/workspace/MyExample.js/
>   - source package.json: /Users/obara.takao/workspace/WebModule/MODULE_package.json
>   - target package.json: /Users/obara.takao/workspace/MyExample.js/package.json
>
>   done.
>
> uupaa.hash.js@0.0.11 node_modules/uupaa.hash.js
```

`npm run sync` コマンドは package.json を参照し必要に応じて npm リポジトリとシンクロを行います。  

また各ファイルのフォーマットチェックやマイグレーションもこのコマンドで行います。

- package.json のフォーマットのチェックとアップグレードを行います
    - package.json が古いフォーマットで書かれている場合は自動的にマイグレーションを行います

- `npm update` を行います
    - node_modules 以下に古いモジュールがあり更新に失敗する場合は `rm -rf node_modules` を実行後に
      `npm run sync` を再実行してください

- WebModule/MODULE_package.json と MyExample.js/package.json の内容の同期を行います
    - run-scripts の内容についても各コマンド毎に個別にアップデートを行います

- DEPRECATED なコードが存在しないかチェックを行い、改修のためのヒントを提示します。
    - pakcage.json
    - lib/{{モジュール名}}.js

package.json を手動で更新した場合は、その都度 `npm run sync` を実行してください


### Add dependencies

MyExample.js の中で別の WebModule で書かれたモジュールを使いたい場合は、以下のようにします。

[package.json](./package.json) の dependencies にモジュールを追加します。  
どのようなモジュールが利用できるかは、[WebModuleList](https://github.com/uupaa/WebModule/wiki/ModuleList) を参照してください。  

```sh
//// 例として foo.bar.js を追加

"dependencies": {
    "uupaa.hash.js": "",
    "foo.bar.js": ""
}
```

dependencies に追加した外部モジュールは、`npm run build` コマンドにおけるコンパイル対象となります。  
不要なモジュールを dependencies に記述したままにすると、ビルド後の JavaScript のサイズが肥大化します。  
不要なモジュールを組み込んでいないか時々確認を行ってください。

### Add devDependencies

MyExample.js の開発中に(一時的に)必要となるモジュールは package.json の devDependencies に記述します。

```sh
//// 例として uupaa.es.js を追加

"devDependencies": {
    "uupaa.es.js": ""
}
```

ユニットテストで必要となるモジュールは dependencies ではなく devDependencies に記述してください。

package.json 変更後は `npm run sync` で変更内容を反映してください。


### Implements

MyExample.js モジュールのコードは、lib/MyExample.js にあります。このファイルに必要な機能を実装していきます。


#### Module has two code blocks

lib/MyExample.js は、`function moduleExporter() { ... }` と `function moduleBody() { ... }` の2つで構成されています。

詳細な説明は [WebModuleIdiom](http://git.io/WebModule) を参照してください。

lib/MyExample.js の`function moduleExporter() { ... }`は、モジュールを global 空間に export し、node で require("MyExample") を出来るようにするための定形的なコードです。  
moduleExporter のコードに手をいれる必要は通常ありません。

```js
// --- WebModule idiom v2 - http://git.io/WebModule --------

(function moduleExporter(moduleName, moduleBody) {
   "use strict";

    var alias  = moduleName in GLOBAL ? (moduleName + "_") : moduleName; // switch module. http://git.io/Minify
    var entity = moduleBody();

    if (typeof modules !== "undefined") {
        GLOBAL["modules"]["register"](alias, moduleBody, entity["repository"]);
    }
    if (typeof exports !== "undefined") {
        module["exports"] = entity;
    }
    GLOBAL[alias] = entity;

})("MyExample", function moduleBody() {

    :
    :

});
```

`function moduleBody() { ... }` がモジュールの実体部分です。

`function MyExample() { ... }` が ES6 でいうところの `class MyExamle` に相当します。

MyExample は MyExample.prototype.concat メソッドを持つシンプルなモジュールです。

最後から2行目で `return MyExample;` を行い、モジュールの実体(ModuleEntity) を戻しています。


```js
// --- WebModule idiom v2 - http://git.io/WebModule --------
(function moduleExporter(moduleName, moduleBody) {

    :
    :

})("MyExample", function moduleBody() {

"use strict";

// --- dependency modules (optional) -----------------------
// --- define / local variables (optional) -----------------
// --- class / interfaces ----------------------------------
function MyExample(value) { // @arg String = "" - comment
    this._value = value || "";
}

MyExample["repository"] = "https://github.com/uupaa/MyExample.js"; // GitHub repository URL. http://git.io/Help
MyExample["prototype"] = Object.create(MyExample, {
    "constructor":  { "value": MyExample          },  // new MyExample(value:String = ""):MyExample
    "concat":       { "value": MyExample_concat   },  // MyExample#concat(a:String):String
});

// --- implements ------------------------------------------
function MyExample_concat(a) { // @arg String
                                     // @ret String
    return this._value + a;
}

return MyExample; // return ModuleEntity
});
```


### Tests

WebModule におけるユニットテストは、test/testcase.js に記述します。  
WebModule には Browser, WebWorkers, Node.js, node-webkit, iPhone Simurator, Travic CI といった様々な環境で動作するテストランナーが付属しています。

```js
var ModuleTestMyExample = (function(global) {

var test = new Test("MyExample", {
        disable:    false,  // テストを無効化します
        browser:    true,   // Browser でテストします
        worker:     true,   // WebWorkers でテストします
        node:       true,   // Node.js でテストします
        nw:         true,   // node-webkit でテストします
        button:     true,   // 再テスト用のボタンを HTML 上に追加します
        both:       true,   // MyExample と MyExample_ の両方をテストします
        ignoreError:false, // ignore error.
    }).add([
        testMyExample_concat,
    ]);

if (IN_BROWSER || IN_NW) {
    //test.add([]);
} else if (IN_WORKER) {
    //test.add([]);
} else if (IN_NODE) {
    //test.add([]);
}

// --- test cases ------------------------------------------
function testMyExample_concat(test, pass, miss) {

    var result = {
            0: new MyExample(   ).concat("a") === "a", // true
            1: new MyExample("b").concat("b") === "bb" // true
        };

    if ( /false/.test(JSON.stringify(result, null, 2)) ) {
        test.done(miss());
    } else {
        test.done(pass());
    }
}

return test.run().clone();

})((this || 0).self || global);
```


テスト項目を限定したい場合は、 new Test(..., options) の該当する項目を false に指定します。 options.both = true を指定すると、ビルド前のコードとビルド後のコード(minified js)の両方を一度にテストします。

options.ignoreError = true を指定すると、エラーがあってもテストを最後まで実行します。

特定の環境用に追加するには、以下のようにテストコードを追加してください。

```js
if (IN_BROWSER) {
    test.add([
        testMyExample_newTest
    ]);
}

function testMyExample_newTest(test, pass, miss) {

    if (テスト成功) {
        test.done(pass());
    } else {
        test.done(miss());
    }
}
```

同期テストだけではなく、非同期テストも行えます。

### Start and Stop server

`npm start` は簡易サーバをポート8000で起動します。

サーバを起動し、`npm t` コマンドを実行すると、ブラウザが立ち上がり、テストが自動的に行われます。

```sh
$ npm start

> Python -m SimpleHTTPServer 8000
```

`npm stop` で起動したサーバを停止できます。


```sh
$ npm stop
```


### Update README.md

MyExample.js/README.md を修正します。また、 package.json にモジュールを検索用のキーワードを埋めこみます。  

```json
{
  "name": "uupaa.myexample.js",
  "version": "0.0.0",
  "description": "My first WebModule.",
  "url": "https://github.com/uupaa/MyExample.js",
  "keywords": ["WebModule"],
    :
}
```

`WebModule` キーワードは削らないようにしてください。他の人が貴方のモジュールを検索できなくなります。


### Coverage

`npm run lint` で eslint が MyExample.js/lib 以下の js ファイルを検査します。

また、`npm run score` でコードの複雑度や品質をチェックするツールが起動します。


### Publish

`npm t`, `npm run lint` や `npm run score` で十分に品質を確保できたら、いよいよ世界に向けて公開です。

公開は簡単です、いつもの git コマンドと `npm publish` を実行するだけです。

```sh
$ git add .
$ git commit -m "first commit"
$ git push

$ npm publish
```


### Wiki

公開が終わったらドキュメントを書きましょう。  
(むしろ最初にドキュメントを書いてからコードを書いても良いでしょう)

ブラウザで `https://github.com/ユーザ名/MyExample.js/wiki` を開き、markdown で Spec や API spec, 動作例を記述してください。

### Congratulations

お疲れ様でした! :satisfied: :beers:


# Appendix

## Directory entry

~/workspace/MyExample.js 以下のディレクトリ構成です

```sh
$ cd
> ~/workspace/MyExample.js

$ tree
.
└── MyExample.js
    ├── bin/                     <- `$ node ../WebModule/run/setup --bin` コマンドで作成されるディレクトリです
    ├── lib/
    │  ├── WebModuleGlobal.js    <- GLOBAL, IN_XXXX といったグローバル変数や assert関数($valid や $keys など)が定義されています
    │  └── MyExample.js          <- モジュールのソースコードです
    ├── lint/
    │  └── plato/                <- npm run socre コマンドが生成するファイルを格納するディレクトリです
    ├── release/                 <- npm run min や npm run build コマンドで生成したファイルを格納するディレクトリです
    │  ├── MyExample.b.min.js    <- browser用にMinify したコードです
    │  ├── MyExample.w.min.js    <- worker用にMinify したコードです
    │  ├── MyExample.n.min.js    <- node用にMinify したコードです
    │  └── MyExample.nw.min.js   <- node-webkit用にMinify したコードです
    ├── test/                    <- npm test で実行するファイルを格納するディレクトリです
    │  ├── template/            <- test/*.js や test/*.html を生成する元となるテンプレートを格納するディレクトリです
    │  │   ├── browser.html     <- test/index.html の元となるテンプレートファイルです
    │  │   ├── node.js          <- test/node.js の元となるテンプレートファイルです
    │  │   ├── nw.html          <- test/nw.html の元となるテンプレートファイルです
    │  │   ├── nw.package.json  <- test/package.json の元となるテンプレートファイルです
    │  │   └── worker.js        <- test/worker.js を生成する元となるテンプレートを格納するディレクトリです
    │  ├── index.html            <- npm run page コマンドが生成するテストページです。Browser と WebWorkers のテストで使用します
    │  ├── node.js               <- npm run page コマンドが生成するテスト用のJavaScriptです。Node.js のテストで使用します
    │  ├── worker.js             <- npm run page コマンドが生成するテスト用のJavaScriptです。WebWorkers のテストで使用します
    │  ├── nw.html               <- npm run page コマンドが生成するテストページです。nw test による node-webkit のテストで使用します
    │  ├── package.json          <- npm run page コマンドが生成するテストページです。node-webkit がこのファイルを参照します
    │  ├── wmtools.js            <- テストで必要となる機能を集約したファイルです。
    │  │                              Reflection.js, Console.js, Valid.js, Help.js, Task.js, Test.js が同梱されています。
    │  └── testcase.js           <- テストケースを記述するファイルです
    ├── .eslintignore            <- npm run hint コマンド用の設定ファイルです
    ├── .eslintrc                <- npm run hint コマンド用の設定ファイルです
    ├── .gitignore               <- gitコマンド用の設定ファイルです
    ├── .npmignore               <- npmコマンド用の設定ファイルです
    ├── .travis.yml              <- Travis-Cl の設定ファイルです
    ├── index.js                 <- Node.js 用のエントリポイントです。require("MyExample.js") で読み込まれるファイルになります
    ├── package.json             <- npm の設定ファイルです
    ├── LICENSE
    └── README.md
```


## Implement module

WebModule では、以下のようなモジュールの設計と実装の目安があります。  
必ずしもこれらを守る必要はありませんが、善処してください。

- テストが可能なように実装してください。テストがされていないモジュールは使用しないでください
- 1 つのモジュールに 1 つのクラスが基本です。
    - [Codec.js](https://github.com/uupaa/Codec.js/tree/master/lib)が行っているように lib/Class1.js, lib/Class2.js のように複数のクラスを実装し Export することもできます
- 1 つのクラスは 200〜400行程度の適切なボリュームで実装してください
- 1 つのクラスにメソッドを10個以上持たせないでください。恐らく複雑すぎます、分割してください
- [WebModuleList][] にあるモジュールも参考にしてください



//// 時間切れここから続行





# Change build target

[package.json](./package.json) の webmodule プロパティ以下を修正することで、ビルドするソースコードの追加や設定の変更が可能です。

--------------------------------------------------------------------

# Improve cycle

コード( lib/MyExample.js )を修正したら、品質の確認とテストを行います。

`$ npm start` で簡易httpサーバを起動し、その後に `npm run test` とタイプすることでビルドとテストが実行されます。  
テスト用のページは http://localhost:8000/MyExample.js/test/index.html でアクセスできます

```sh
$ npm start             # 簡易httpサーバをポート8000で起動します
$ npm stop              # 簡易httpサーバを終了します
$ npm test              # node.js + browser + worker でテストを行います
$ npm run browser       # ブラウザで lib/MyExample.js をテストします
$ npm run node          # node.js で lib/MyExample.js をテストします
$ npm run noded         # --debug-brk オプション付きで node.js で lib/MyExample.js をテストします
$ npm run sim           # iOS Simulator を起動し Simulator 上で browser + worker のテストを行います
$ npm run simx          # iOS Simulator を終了します
$ nw test               # node-webkit で lib/MyExample.js をテストを行います

$ npm run test          # npm run min を実行後に npm run node, npm run browser を実行します
$ npm run min           # lib/MyExample.js を minify し、release/MyExample.*.min.js を作成します。
$ npm run build         # lib/MyExample.js と dependencies に記述された依存モジュールのソースコードを一緒にビルドし release/MyExample.*.min.js を作成します

$ npm run hint          # jshint lib/*.js を実行し、ソースコードを静的に検査します
$ npm run score         # plato によるカバレッジを実施し、スコアをブラウザに表示します。
```


## Build

`npm run min` や `npm run build` コマンドを実行すると `release/MyExample.*.min.js` を生成します。  
`*` の部分には Browser なら b が、Worker なら w が、Node なら n が入ります。

ビルドに失敗した場合は、中間ファイル(`release/.Minify.tmp.js`) を確認してください

package.json に修正を加える事で、ビルドセッティングを変更できます。  
デフォルトの設定は以下のようになっています。[minify.js に指定可能な引数](https://github.com/uupaa/WebModule/blob/master/run/minify.js)を参照してください。

```js
  "scripts": {
    "min":          "node ../WebModule/run/minify.js --verbose --strict --keep --pretty",
    "build":        "node ../WebModule/run/minify.js --verbose --strict --module"
  }
```


## Do test

`npm test` コマンドでテストが走ります。テスト対象は lib/MyExample.js と release/MyExample.*.min.js です。

最初に `test/node.js` による Node.js のテストが走り、  
次に `test/index.html` と `test/worker.js` によるブラウザ上でのテストが始まります。

- テストは最初 `lib/MyExample.js` に対して node → browser → worker の順番で行い、次に `release/MyExample.*.min.js` に対して行います
- テスト成功でブラウザの画面が緑に、失敗で赤くなります
- [Closure Compiler][] による `MyExample.*.min.js` のコンパイルに失敗している場合も赤くなります
- Closure Compiler の ADVANCED_OPTIMIZATIONS MODE に対応したコードを記述していない場合もコンパイルに失敗します。
    - `function SomeAPI() { return { foo: 123 }; }` のように記述している場合は、識別子 foo がコンパイラによりリネームされ解決できなくなっている可能性があります
    - 解決するには、minify されているコードを展開し、コンパイル前のコードと照らし合わせを行います
        - `MyExample.*.min.js` を DevTools 上で開き、Minify されているコードを展開(`{ }`をクリック)します
        - ![](http://gyazo.com/c089eb02d3fad1bae83d28fe69b69a63.png)
    - リネームされたくない名前やプロパティは `global.MyExample.hoge = 1;` ではなく `global["MyExample"]["hoge"] = 1;` のように保護してください。


## Coverage

モジュールの作成がひと通り終わったら、モジュールの静的解析を行いコードの品質を明確にします。

- `npm run lint` コマンドを実行すると、[JSHint][] によるテストが行われます。
- `npm run score` コマンドを実行すると、[Plato][] による静的解析が行われ、スコアをブラウザに表示します。

![](http://gyazo.com/cf9fa5f8746e9045edecd989d43669bf.png)

- lint erros をゼロにし、Average Maintainability は65点以上を目指して下さい。60点以下は赤点です
- JSHint のチェックを緩和するには、 MyExample.js/.jshintrc を修正してください
- 問題が発覚した場合は、コードを修正 → `npm run hint` → `npm test` を繰り返し、動作をチェックしつつ修正していきます

------------------------------------------------------

# Update README.md

モジュールの作成と品質向上作業が終わったら、MyExample.js の README.md を修正します。


--------------------------------------------------------------------

# Commit and publish

コードが公開可能なクオリティに達した事を確認できたら、GitHub への push と npm publish で世界にモジュールを公開しましょう。

- `npm run patch` を行うと、package.json に記述されている version: "0.0.x" の x が 1 上がります。
    - このような version x.y.z のような3桁のバージョン表記は [Semver](https://www.npmjs.org/doc/misc/semver.html) と呼ばれています。
    - x がメジャーバージョン, y がマイナーバージョン, z がパッチバージョンです。
    - 大幅で破壊的な変更を行い、互換性がなくなる修正をしてしまった場合は、x を +1 します。
    - それほどインパクトがない機能の追加や修正を行った場合は場合は、y を +1 します。
    - バグフィックスなど軽微な修正を行った場合は、z を +1 します。
    - package.json の version を上げずに npm publish を繰り返すと publish 時にエラーになります。

    ```sh
    $ npm run patch         # update patch version

    > update patch version. 0.0.0 -> 0.0.1
    ```

- git へのコミットと npm への publish は以下のようにします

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
> #    new file:   lib/MyExample.js
> #    new file:   package.json
> #    new file:   test/index.html
> #    new file:   test/node.js
> #    new file:   test/worker.js
> #    new file:   test/testcase.js

$ git commit -m "first commit"
$ git push

$ npm publish

```

# Write documents

npm publish が終わったら GitHub/Wiki に Markdown でドキュメントを記述します。

`open https://github.com/uupaa/MyExample.js/wiki/MyExample` コマンドを実行するか、  
`open test/index.html` でブラウザを開き DevTools のコンソールで `MyExample.help` ENTER とタイプします。

```sh
$ open https://github.com/uupaa/MyExample.js/wiki/MyExample
```

表示されたリンクから、 `Reference:` のリンクをクリックすると、GitHub の MyExample.js の wiki ページが生成されます。  

新しく生成された wikiページに、API の説明を記述してください。


```markdown
    # MyExample.js

    MyExample.js は、WebModule の機能を説明するためのダミーライブラリです。

    ## MyExample

    new MyExample(value:Number) は、MyExample クラスのインスタンスを生成します。  
    value には数値を指定します。

    ```js
    function MyExample(value) { // @arg Number: the valud.
        this._value = value;
    }
    ```


    ## MyExample.prototype.value

    MyExample#value():Number は、[MyExample](#MyExample) で渡された value を返します。

    ```js
    function MyExample_value() { // @ret Number:
        return this._value;
    }
    ```

    ## MyExample.prototype.isNumber

    MyExample#isNumber():Boolean は、[MyExample](#MyExample) で渡された value が Number 型なら true を返します。

    ```js
    function MyExample_isNumber() { // @ret Boolean:
        return typeof this._value === "number";
    }
    ```

    ## MyExample.prototype.isInteger

    MyExample#isInteger():Boolean は、[MyExample](#MyExample) で渡された value が Number 型で端数を持たない場合に true を返します。

    ```js
    function MyExample_isInteger() { // @ret Boolean:
        return typeof this._value === "number" &&
               Math.floor(this._value) === this._value;
    }
    ```

```

ドキュメントの記述が面倒だな… と感じたら、[こちらのエントリ](https://gist.github.com/uupaa/58fff55dc4c074aec311)を御覧ください。





[WebModule]: https://github.com/uupaa/WebModule/wiki/WebModule
[repositories]: https://github.com/uupaa?tab=repositories
[Closure Compiler]: https://developers.google.com/closure/compiler/
[JSHint]: https://www.google.co.jp/search?q=JSHint
[Plato]: https://github.com/es-analysis/plato
