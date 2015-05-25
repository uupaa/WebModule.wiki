`npm publish` が終わったら GitHub/Wiki に Markdown でドキュメントを記述します。

`open https://github.com/uupaa/MyExample.js/wiki/MyExample` コマンドを実行するか、  
`open test/index.html` でブラウザを開き DevTools のコンソールで `MyExample.help` ENTER とタイプし表示されるリンクをクリックします。

wikiページに、MyExample.js の Spec や API spec, 動作例を記述してください。書式は Markdown でお願いします。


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

ドキュメントの記述が面倒だな… 嫌だな… と感じたら、[こちらのエントリ](https://gist.github.com/uupaa/58fff55dc4c074aec311)を御覧ください。

