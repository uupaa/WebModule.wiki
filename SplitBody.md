このエントリでは、JavaScript コードのヘッダとボディを分離する理由について述べます。

### コードはどんな時に読まれるか
あなたのコードはどんな時に読まれるのでしょう?

- 80% の時間は「どんな機能があるか」を知るために使われます。
    - 「どんな API があるのか」「どんな引数で何を返すのか」を知るために何度も何度もチラチラと見られます。
- 残り 20% の時間は「実装の確認のため」に読まれます。
    - デバッグする場合はこちらです。

あなたのコードは API の確認のために読まれています。

### コードを読む人はどんな人か
また、あなたのコードを読む人はどんな人でしょう? 

- デバッグのために読む人。時間に余裕が無く、イライラしているかもしれません、恐らくは無関係な部分は読み飛ばしたいと考えています。またどこを見ればよいのか瞬時に知りたいと考えています。
- 興味本位でコードを読む人。とりあえず上から下まで軽く読み流します。
- 評価のためにコードを読む人。数秒〜数分でコードの質とコーディングセンスの良し/悪しも同時に読まれています。

### あなたのコードは読む人の要求に答えているか

コードを読む人の殆どは「API を素早く確認したい」のです。

このような期待に応える術をもたない人や、そもそも読み手の行動をイメージできない人は、API を集中的に記載したヘッダ部分を作らず、実装(ボディ)にAPIの定義を混ぜ込んだ練度の低いごちゃごちゃとしたコードを書きます。

このようなコードは、時間当たりに得られる情報量が低いと考えられるため、多忙な人からは「あまり読みたくないコード」「汚いコード」と判断されてしまう事になります。  
(コードの読み手が、転職希望先の(多忙を極める)面接官だった場合は、どうなるでしょうか?)

## どうすればよいか

最も良い方法は、コードの先頭部分(ヘッダ部分,最初の1〜2画面内)に API の一覧を記載することです。  
コードのヘッダを一瞥すれば、そのコードに実装されている 60〜80% の情報を得られる状態にします。

これまで説明してきた考え方は、特別な新しいアイデアではなく、
C/C++ では既にヘッダファイル(.h)として実現されているものです。

### 悪い例
```js
// 見通しが悪く、読み手の時間を奪うダメな実装例
(function(window, undefined) {
var MyClass = function() {
};

MyClass.prototype.method1 = function(arg1) {
    ...
};
...
MyClass.prototype.method29 = function(arg1, arg2, arg3) {
    ...
};
MyClass.prototype.method30 = function(arg1, arg2) {
    ...
};

window.MyClass = MyClass;
})(window);
```

### 良い例
```js
(function(global) {

// --- class / interfaces ----------------------------------
function MyClass() {
}

MyClass.prototype = {
    constructor:  MyClass,          // new MyClass():MyClass
    method1:      MyClass_method1,  // MyClass#method1(arg1:Any):this
      :
    method29:     MyClass_method29, // MyClass#method29(arg1:Any, arg2:Boolean, arg3:String):this
    method30:     MyClass_method39  // MyClass#method30(arg1:Any, arg2:Number):this
}; 
// --- implements ------------------------------------------
function MyClass_method1(arg1) {
    ...
}
...
function MyClass_method29(arg1, arg2, arg3) {
    ...
}
function MyClass_method30(arg1, arg2) {
    ...
}
// --- exports ---------------------------------------------
global["MyClass"] = MyClass;

})((this || 0).self || global);
```