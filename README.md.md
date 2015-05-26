モジュールを公開する前に、~/workspace/MyExample.js/README.md を更新し、概要や使い方を簡単に説明しましょう。

サンプルコードや API Spec など、より詳細なドキュメントは README.md に直接かかず GitHub/wiki に記述し README からリンクしてください。

README.md に色々書いてしまうと、エディタで開けなくなる時があります。

> node_modules 以下に設置されるモジュールは README.md の内容が package.json に埋め込まれます。
> そのため、あまりに長いと、package.json をエディタで開いた際にエディタがフリーズしてしまいます


## README.md

以下は [README.md](https://github.com/uupaa/WebModule/blob/master/MODULE_README.md) の雛形です。

```md

    # <<REPOSITORY_FULLNAME>> [![Build Status](https://travis-ci.org/<<GITHUB_USER_NAME>>/<<REPOSITORY_FULLNAME>>.png)](http://travis-ci.org/<<GITHUB_USER_NAME>>/<<REPOSITORY_FULLNAME>>)

    [![npm](https://nodei.co/npm/<<GITHUB_USER_NAME>>.<<LOWER_REPOSITORY_FULLNAME>>.png?downloads=true&stars=true)](https://nodei.co/npm/<<GITHUB_USER_NAME>>.<<LOWER_REPOSITORY_FULLNAME>>/)

    <<DESCRIPTION>>

    ## Document

    - [<<REPOSITORY_FULLNAME>> wiki](https://github.com/<<GITHUB_USER_NAME>>/<<REPOSITORY_FULLNAME>>/wiki/<<REPOSITORY_NAME>>)
    - [WebModule](https://github.com/uupaa/WebModule)
        - [Slide](http://uupaa.github.io/Slide/slide/WebModule/index.html)
        - [Development](https://github.com/uupaa/WebModule/wiki/Development)

    ## Run on

    ### Browser and node-webkit

    ```js
    <script src="lib/<<REPOSITORY_FULLNAME>>"></script>
    <script>
        ...
    </script>
    ```

    ### WebWorkers

    ```js
    importScripts("lib/<<REPOSITORY_FULLNAME>>");

    ```

    ### Node.js

    ```js
    require("lib/<<REPOSITORY_FULLNAME>>");

    ```

```
