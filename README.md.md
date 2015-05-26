モジュールを公開する前に、~/workspace/MyExample.js/README.md を更新し、概要や使い方を簡単に説明しましょう。

なお、詳細な内容は README.md に書かず GitHub/wiki に記述してください。

- 依存モジュールとして node_modules 以下に設置する際に、README.md が package.json の中に埋め込まれます
- あまりに長いと、package.json をエディタで開いた際にエディタがフリーズしてしまいます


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
