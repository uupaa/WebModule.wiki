WebModule には、バリデート関数 `$valid`, `$type`, `$keys`, `$some`, `$args` があります。  
これらは lib/WebModule.js で定義されており、関数の実体は test/wmtools.js に定義されています。

```js
// --- validate and assert functions -----------------------
//{@dev https://github.com/uupaa/WebModule/wiki/Validate
GLOBAL["$type"]  = function(value, types)                 { return GLOBAL["Valid"] ? GLOBAL["Valid"].type(value, types) : true; };
GLOBAL["$keys"]  = function(value, keys)                  { return GLOBAL["Valid"] ? GLOBAL["Valid"].keys(value, keys)  : true; };
GLOBAL["$some"]  = function(value, candidate, ignoreCase) { return GLOBAL["Valid"] ? GLOBAL["Valid"].some(value, candidate, ignoreCase) : true; };
GLOBAL["$args"]  = function(api, args)                    { if (GLOBAL["Valid"]) { GLOBAL["Valid"].args(api, args); } };
GLOBAL["$valid"] = function(value, api, highlihgt)        { if (GLOBAL["Valid"]) { GLOBAL["Valid"](value, api, highlihgt); } };
//}@dev
```


## $valid

$valid(value:Boolean, api:Function, highlihgt:String = ""):void は、value が falsy なら例外を発生し、DevTools のコンソールに関数のダンプと Help(api) コマンドの内容を出力します。

```js
function foo(id) { // @arg Number|String = ""

//{@dev
    $valid(id, foo, "id"); // -> id = 0 は falsy なので例外が発生します
//}@dev

}

foo(0);
```


## $type

$type(value:Any, types:TypeNameString):Boolean は、value の型が types のいずれかの型名と一致する場合に true を返します。  
型名は大文字小文字を区別します。

```js
function foo(id) { // @arg Number|String = ""

//{@dev
    $valid($type(arg, "Number|String|omit"), foo, "id");
//}@dev

}

foo([1,2]); // -> Arrayは許可されていないため例外が発生します
```

以下の型名は大文字小文字を区別せず比較します。

```
        "omit",
        "null",
        "void",
        "undefined",
        "INTEGER",
        "INT32",
        "INT16",
        "INT8",
        "UINT32",
        "UINT16",
        "UINT8",
        "percent",
```

以下の型名も利用可能です。

```js

        "Any":
        "this":
        "TypedArray":
        "FunctionArray":
        "AARRGGBB":
        "RRGGBBAA":
        "RRGGBB":
        "TransferableObject":
        "TransferableObjects":
        "TransferableObjectArray":
```

## $keys

$keys(value:Object, keys:String):Boolean は、`keys = Object.keys(value)` を行い、keys に想定外のキーが含まれている場合に false を返します。  
keys には `|` で連結したキーワードを文字列で指定します。

$keys を使うと、オプショナルな引数の typo チェックを手軽に行えます。

```js
function bar(options) { // @arg Object = null - { help, verbose, dir }

//{@dev
    $valid($type(options, "Object|null"), bar, "options");
    $valid($keys(options, "help|verbose|dir"), bar, "options");
//}@dev

}

bar({ dirs: "./" }); // -> プロパティ名に "dirs" は許可されていないため例外が発生します
```



## $some

$some(value:String, candidate:Object|String, ignoreCase:Boolean = false):Boolean は、value が candidate の何れと一致する場合に true を返します。  
candidate には `|` で連結したキーワードを文字列で指定します。  
ignoreCase が true なら大文字小文字を無視して比較します。


```js
function piyo(colorName) { // @arg CSSColorNameString - "red", "green", "blue", "yellow", "black"

//{@dev
    $valid($some(colorName, "red|green|blue|yellow|black", true), piyo, "colorName");
//}@dev

}

piyo("mega-yellow"); // -> "mega-yellow" は colorName に含まれないため例外が発生します
```


## $args

$args(api:Function, args:Array|ArrayLike):void は、api で指定された関数の内側に書かれた `@arg ...`, `@var_args ...`, `@ret ...` を認識し、全ての引数と戻り値に対してバリデーション( `$valid($type(...))` 相当のコード) を実行します。

```js
function multiple(a,   // @arg UINT32 = 0
                  b) { // @arg UINT32 = 0
                       // @ret UINT32
//{@dev
    $args(multiple, arguments);
//}@dev

}

multiple(123, 45.6); // -> 第二引数が UINT32 ではないため例外が発生します
```



## UnionType

関数が引数で複数の型を受け取る場合に、その引数の型は UnionType になります。  
UnionType は `｜` で連結して表現します。

```js
function huga(arg) { // @arg Number|String

}
```

## Any

関数が引数であらゆる型を受け取る場合に、その引数の型は Any になります。  

```js
function moga(arg) { // @arg Any

}
```


## Function Attribute

WebModule では、Attribute(`@...`)を使い、関数の機能と役割をマークアップすることができます。

```js
function Foo(id,        // @arg Number|String = "" - object id.
             callback,  // @arg Function - callback(id:String):void
             options) { // @arg Object = null - { key, value }
}
```

- 引数
    - `@arg Type1` - 型を指定します
    - `@arg Type1|Type2` - 型を`|`で連結し複数指定することもできます
    - `@arg Type1|Type2 = defaultValue` - デフォルト値を指定することもできます
    - `@arg Type1|Type2 = defaultValue - comment` - `-` を追加することでコメントを記述できます
    - `@arg String|Boolean = false - options.verbose`
- 可変長引数
    - `@var_args Type1` - 型を指定します
    - `@var_args Type1|Type2` - 型を`|`で連結し複数指定することもできます
    - `@var_args Type1|Type2 - comment` - `-` を追加することでコメントを記述できます
    - `@var_args Node - HTML nodes`
- 戻り値
    - `@ret Type1` - 型を指定します
    - `@ret Type1|Type2` - 型を`|`で連結し複数指定することもできます
    - `@ret Type1|Type2 - comment` - `-` を追加することでコメントを記述できます
    - `@ret Uint8Array - UTF8 array. [u8, ...]`
- 概要
    - `@desc comment` - description を 1行で記述します
    - `@desc convert string to Base64String.`
- 例外
    - `@throw Type("message")` - 関数が発生させる可能性のある例外とメッセージを記述します
    - `@throw TypeError("invalid args")`
- 廃止予定
    - `@deprecated comment` - 廃止予定なことをコメント付きで表明します
    - `@deprecated version 0.3 and later`
- その他
    - `@...` - その他の属性も利用可能です
    - `@... comment` - コメントも付与できます
    - `@see this function spec https://.../wiki/`

`@arg` の 例:

```
- `@arg String`
- `@arg String = ""`
- `@arg Number|Integer = 0`
- `@arg Number|Integer = 0 - value`
- `@arg URLStringArray = [] - [URLString, ...]`
```





# Decorated type

`@arg ...` や `$type("...")` には `String` や `Number` などの基本的な型名の他に、`URLString` や `NumberArray` などのように修飾された型名とユーザが独自に定義した形名が使用できます。  
このような型はデコレーションされた型(DecoratedType)と呼びます。

DecoratedType は、String などの基本型よりも、詳細度が高くなるため、WebModule の多くの場所で使用されています。

| 型の性質              | Basic<br />Type | DecoratedType |
| ----------------------|---------------|-----------------------|
| URL文字列             | String        | `@arg URLString - "url"` |
| 絶対URLの文字列       | String        | `@arg AbsoluteURLString - "http://..."` |
| 絶対URLの文字列<br />の配列 | String        | `@arg AbsoluteURLStringArray - ["http://...", ...]` |
| 数値の配列            | Array         | `@arg NumberArray - [number, ...]` |
| StringのKeyと<br />NumberのValueを<br />ペアにした配列 | Array | `@arg StringKeyAndNumberValuePairArray -` `[` <br /> `<key:String, value:Number>` `, ...` <br /> `]` |



