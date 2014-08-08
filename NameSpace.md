# WebModule の名前空間(namespace) について

## 現状(2014-08-08)のまとめ

WebModule の名前空間は、いくつかの制約を出発点に設計を行っています。

1. github の名前空間の制約
    - 使用できる文字種は A-Za-z0-9._- のみ
2. npm の名前空間の制約
    - 使用できる文字種は a-z0-9._ のみ
    - 使いたいシンプルなワードは大抵誰かに取得されている
3. ブラウザのglobal名前空間の制約
    - 使用できる文字種は (A-Za-z_)(A-Za-z0-9_)* のみ
    - 突然ジェネリック(一般的)なワードがglobal以下に追加され、既存のモジュールと衝突する危険性がある
4. Browser, WebWorkers, Node.js でコンパイルせず、そのまま動作する

これらを踏まえた結果、次のような名前空間になっています。

|                      | 例                              | 命名規則                 |
|----------------------|---------------------------------|--------------------------|
| GitHubユーザ名       | uupaa                           | A-Za-z0-9_のみ<br />これ以外はアンダーバーに置換し使用する |
| モジュール名         | Foo                             | A-Za-z0-9_のみ<br />CamelCase |
| GitHubモジュール名   | Foo.js                          | モジュール名の末尾に言語名を付与した名前  |
| GitHubのURL          | https://github.com/uupaa/Foo.js |  |
| GitHubリポジトリ     | git@github.com:uupaa/Foo.js.git |  |
| npmモジュール名      | uupaa.foo.js                    | a-z0-9._ のみ。<br />(GitHubユーザ名.GitHubモジュール名).toLowerCase() |
| global["..."]        | global["Foo"]                   | global["モジュール名"] |
| requre("...")        | require("uupaa.foo.js")         | require("npmモジュール名") |


ポイントは2つあります。

1. require("...")で使用する npmモジュール名(uupaa.foo.js)には GitHubユーザ名 が付与されているため、npmの名前空間においてもユニークです。衝突しません。
2. 一方、global["..."]で使用するモジュール名(Foo)は **ユニークではなく衝突します。**
    - JavaScript の global 空間に何か新しい名前が追加されるたびに、 **衝突する危険性をはらんでいます。**
    - 実際に global["Proxy"] が衝突しました

この例におけるモジュールの実装と、利用する側のユーザコードはこのようになります。

### モジュール

```js
// lib/Foo.js
(function(global) {

function Foo() {}

Foo["repository"] = "https://github.com/uupaa/Foo.js";

// --- exports ---------------------------------------------
if ("process" in global) {
    module["exports"] = Foo;
}
global["Foo" in global ? "Foo_" : "Foo"] = Foo;

})((this || 0).self || global);
```

### ユーザコード

```sh
$ git clone git@github.com:uupaa/Foo.js.git
$ cd Foo.js
$ npm install
```

#### Browser
```js
<script src="./lib/Foo.js"></script>
<script>
var Foo = global["Foo"] || require("uupaa.foo.js");
var foo = new Foo();
</script>
```

#### Node.js
```js
var Foo = global["Foo"] || require("uupaa.foo.js");
var foo = new Foo();
```

## 新しい名前空間について

新しい WebModule の名前空間は以下のようにしたいと考えています。

基本的には今の設計を引き継ぎつつ、モジュール名の先頭に"WM"またはユーザ独自のプリフィクスを付与することで、global["..."] においても **ユニークであることを保証したい** と考えています。

プリフィクスの付与は、REQUIRED(しなければならない)ではなく、RECOMMENDED(すべきである)扱いとします。

|                       | 例                              | 命名規則                 |
|-----------------------|---------------------------------|--------------------------|
| GitHubユーザ名        | uupaa                           | A-Za-z0-9_のみ<br />これ以外はアンダーバーに置換し使用する |
| モジュールプリフィクス | WM                             | CamelCase または UPPER_CASE |
| モジュール名          | WMFoo                           | A-Za-z0-9_のみ<br />モジュールプリフィクス + CamelCase |
| GitHubモジュール名    | WMFoo.js                        | モジュール名の末尾に言語名を付与した名前  |
| GitHubのURL           | https://github.com/uupaa/WMFoo.js |  |
| GitHubリポジトリ      | git@github.com:uupaa/WMFoo.js.git |  |
| npmモジュール名       | uupaa.wmfoo.js                  | a-z0-9._ のみ。<br />(GitHubユーザ名.GitHubモジュール名).toLowerCase() |
| global["..."]         | global["WMFoo"]                 | global["モジュール名"] |
| requre("...")         | require("uupaa.wmfoo.js")       | require("npmモジュール名") |

この例におけるモジュールの実装と、利用する側のユーザコードはこのようになります。

### モジュール

```js
// lib/WMFoo.js
(function(global) {

function WMFoo() {}

WMFoo["repository"] = "https://github.com/uupaa/WMFoo.js";

// --- exports ---------------------------------------------
if ("process" in global) {
    module["exports"] = WMFoo;
}
global["WMFoo" in global ? "WMFoo_" : "WMFoo"] = WMFoo;

})((this || 0).self || global);
```

### ユーザコード

```sh
$ git clone git@github.com:uupaa/WMFoo.js.git
$ cd WMFoo.js
$ npm install
```

#### Browser
```js
<script src="./lib/WMFoo.js"></script>
<script>
var WMFoo = global["WMFoo"] || require("uupaa.wmfoo.js");
var foo = new WMFoo();
</script>
```

#### Node.js
```js
var WMFoo = global["WMFoo"] || require("uupaa.wmfoo.js");
var foo = new WMFoo();
```


