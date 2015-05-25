`npm run sync` コマンドは、開発が進められるように様々なファイルの状態を検査し、必要に応じて環境を整えます。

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
