### Add dependencies

[MyExample.js](./MyExample.js) から、他のモジュールの API を呼び出すには、[package.json](./package.json) の dependencies にそのモジュールを追加し、依存関係があることを明記する必要があります。  

どのようなモジュールが利用できるかは、[WebModuleList](https://github.com/uupaa/WebModule/wiki/ModuleList) を参照してください。  

```sh
//// 例として foo.bar.js を追加しています

"dependencies": {
    "uupaa.hash.js": "",
    "foo.bar.js": ""
}
```

dependencies に追加した外部モジュールは、[`npm run build`](./npm-run-scripts#npm-run-build) コマンドにおけるコンパイル対象となります。  
不要なモジュールを dependencies に記述したままにすると、ビルド後の JavaScript のサイズが肥大化します。  
不要なモジュールを組み込んでいないか時々確認を行ってください。

### Add devDependencies

MyExample.js の開発中に(一時的に)必要となるモジュールは [package.json](./package.json) の devDependencies に記述します。

```sh
//// 例として uupaa.es.js を追加

"devDependencies": {
    "uupaa.es.js": ""
}
```

ユニットテストで必要となるモジュールは dependencies ではなく devDependencies に記述してください。

package.json 変更後は [`npm run sync`](./npm-run-scripts#npm-run-sync) で変更内容を反映してください。
