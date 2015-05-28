test/wmtools.js を読み込んでいるとDevToolsのコンソールで Help コマンドが使用可能になります。

# 使い方

ブラウザの DevTools のコンソールを開き、 Help("keyword") や keyword.help とタイプすると状況に応じたヘルプを表示します。

以下は Help コマンドの使用例です。

## Module名やClass名で検索

以下のいずれかのコマンドで MyExample の情報を表示します

```sh
$ MyExample.help

$ "MyExample".help

$ Help(MyExample)

$ Help("MyExample")
```

```js
    function MyExample(value) { // @arg String = "" - comment
    //{@dev
        $valid($type(value, "String|omit"), MyExample, "value");
    //}@dev

        this._value = value || "";
    }
```

<pre>
```
    ▶ Google Search( MyExample ):
        <a href="http://www.google.com/search?lr=lang_ja&q=MyExample">http://www.google.com/search?lr=lang_ja&q=MyExample</a>
    ▶ WebModule Reference:
        <a href="https://github.com/uupaa/MyExample.js/wiki/MyExample#">https://github.com/uupaa/MyExample.js/wiki/MyExample#</a>
</pre>
```

## Method名で検索

以下のいずれかのコマンドで MyExample.prototype.concat の情報を表示します。

`Help("MyExample#concat")` は `Help("MyExample.prototype.concat")` の `prototype` を `#` で省略したものです。

```sh
$ MyExample.prototype.concat.help

$ Help(MyExample.prototype.concat)

$ Help("MyExample#concat")

$ Help("MyExample.prototype.concat")
```

```js
    function MyExample_concat(a) { // @arg String
                                   // @ret String
    //{@dev
        $valid($type(a, "String"), MyExample, "a");
    //}@dev

        return this._value + a;
    }
```
<pre>
    ▶ Google Search( MyExample.prototype.concat ):
        <a href="http://www.google.com/search?lr=lang_ja&q=MyExample.prototype.concat">http://www.google.com/search?lr=lang_ja&q=MyExample.prototype.concat</a>
    ▶ WebModule Reference:
        <a href="https://github.com/uupaa/MyExample.js/wiki/MyExample#wiki-myexampleprototypeconcat">https://github.com/uupaa/MyExample.js/wiki/MyExample#wiki-myexampleprototypeconcat</a>
</pre>



## ES3〜ES7キーワードやネイティブAPIの検索

ES3からES7までの予約語やキーワード、またブラウザAPIなどのネイティブに実装されているAPIをキーワードに指定できます。  

キーワードを GLOBAL コンテキストから検索し見つからない場合はGoogleの検索リンクを表示します。また Array や Object など一般的なJavaScriptキーワードの場合は[MDN][]への検索リンクを表示します。

```sh
$ Array.isArray.help

$ Help("Array.isArray")
```

```js
    function isArray() { [native code] }
```

<pre>
    ▶ Google.search( Array.isArray ):
        <a href="http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=Array.isArray">http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=Array.isArray</a>
    ▶ MDN.search( Array.isArray ):
        <a href="http://www.google.com/search?btnI=I%27m+Feeling+Lucky&lr=lang_ja&ie=UTF-8&oe=UTF-8&q=MDN%20Array.isArray">http://www.google.com/search?btnI=I%27m+Feeling+Lucky&lr=lang_ja&ie=UTF-8&oe=UTF-8&q=MDN%20Array.isArray</a>
</pre>


```sh
$ Array.prototype.every.help

$ Help("Array#every")
```

```js
    function every() { [native code] }
```

<pre>
    ▶ Google.search( Array.prototype.every ):
        <a href="http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=Array.prototype.every">http://www.google.com/search?lr=lang_ja&ie=UTF-8&oe=UTF-8&q=Array.prototype.every</a>
    ▶ MDN.search( Array.prototype.every ):
        <a href="http://www.google.com/search?btnI=I%27m+Feeling+Lucky&lr=lang_ja&ie=UTF-8&oe=UTF-8&q=MDN%20Array.prototype.every">http://www.google.com/search?btnI=I%27m+Feeling+Lucky&lr=lang_ja&ie=UTF-8&oe=UTF-8&q=MDN%20Array.prototype.every</a>
</pre>

[MDN]: https://developer.mozilla.org/ja/

