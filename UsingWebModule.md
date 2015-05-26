
他の方が作成したモジュールを利用する場合も、WebModule のセットアップが必要です。


1. WebModule とツール一式をローカルに[インストール](./Install)し、[セットアップ](./npm-run-scripts#npm-run-setup)を行います。[開発環境](./TutorialEnviromnet)についても参照してください

2. GitHub 上でリポジトリを作成しローカルにリポジトリをクローンします

3. 利用したいモジュールの名前を [WebModuleList](https://github.com/uupaa/WebModule/wiki/ModuleList) から選び package.json の dependencies に追加します(例: foo.bar.js)

    ```
      "dependencies": {
        "uupaa.hash.js": "",
        "foo.bar.js": ""
      }
    ```

4. [`npm run sync`](./npm-run-scripts#npm-run-sync) を実行すると、package.json の変更が反映され、node_modules/foo.bar.js/* のインストールが行われます
