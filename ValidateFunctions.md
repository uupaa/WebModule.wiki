### Function Attribute

Attribute(属性)を使い、関数の機能と役割をマークアップすることができます。  

|            | Syntax                                            | Example |
|------------|---------------------------------------------------|---------|
| 引数       | @arg TYPE[｜TYPE...]<br />[= DEFAULT-VALUE]<br />[- COMMENT] | `@arg String|Boolean = false - options.verbose` |
| 可変長引数 | @var_args TYPE [- COMMENT]                        | `@var_args Node - HTML nodes` |
| 戻り値     | @ret TYPE [- COMMENT]                             | `@ret Uint8Array - UTF8 array. [u8, ...]` |
| 概要       | @desc COMMENT                                     | `@desc convert string to Base64String.` |
| 例外       | @throw ERROR_TYPE("MESSAGE")                      | `@throw TypeError("invalid args")` |
| 廃止予定   | @deprecated [COMMENT]                             | `@deprecated version 0.3 and later`  |
| その他     | @... [COMMENT]                                    | `@see document https://.../wiki/` |

- UnionType(複数の型) を受け付ける引数は、パイプ(｜)で連結して表現します
- あらゆる型を受け取る引数には Any を指定できます
    - `@arg Object|Any = null - options`

例: `@arg`

- `@arg String`
- `@arg String = ""`
- `@arg Number|Integer = 0`
- `@arg Number|Integer = 0 - value`
- `@arg URLStringArray = [] - [URLString, ...]`



`$args(fn, arguments)` は `@arg ...`, `@var_args ...`, `@ret ...` を認識し、全ての引数と戻り値に対してバリデーション( `$valid($type(...))` 相当のコード) を実行します。


### Decorated type

`@arg ...` や `$type("...")` には `String` や `Number` などの基本的な型名の他に、`URLString` や `NumberArray` などのように修飾された型名とユーザが独自に定義した形名が使用できます。  
このような型はデコレーションされた型(DecoratedType)と呼びます。

DecoratedType は、String などの基本型よりも、詳細度が高くなるため、WebModule の多くの場所で使用されています。

| 型の性質              | BasicType     | DecoratedType |
| ----------------------|---------------|-----------------------|
| URL文字列             | String        | `@arg URLString - "url"` |
| 絶対URLの文字列       | String        | `@arg AbsoluteURLString - "http://..."` |
| 絶対URLの文字列の配列 | String        | `@arg AbsoluteURLStringArray - ["http://...", ...]` |
| 数値の配列            | Array         | `@arg NumberArray - [number, ...]` |
| StringのKeyと<br />NumberのValueをペアにした配列 | Array | `@arg StringKeyAndNumberValuePairArray - [`<key:String, value:Number>`, ...]` |



