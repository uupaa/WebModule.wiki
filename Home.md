[WebModule](./WebModule) は巨大な建造物を安全に建築する方法を示した工法(フォーマット)です。  
WebModule を取り入れれば、そびえ立つ[九龍城](https://www.google.co.jp/search?q=%E4%B9%9D%E9%BE%8D%E5%9F%8E&safe=off&es_sm=91&source=lnms&tbm=isch&sa=X&ei=XMerVKfYG4ezmwX73YDICQ&ved=0CAgQ_AUoAQ&biw=1136&bih=737)のような、もう一体どこから手を付けたら… といった事にはなりません。

WebModule フォーマットで書かれた部品は、コードの品質が評価され、テストがあり、
ドキュメントを記述する事が義務付けられています。

いきなり全てを取り入れるのは難しいと思いますが、    
真似出来そうなエッセンスがありましたら、ぜひ貴方のプロジェクトにも取り入れてみてください!

## WebModule が提供するもの

WebModule は、

- JavaScript や AltJS で書かれており
- Mobile Web Application 向けに最適化された
- シンプルで
- テストがあり
- どこでも動作し
- 品質が数値化され
- 良質のドキュメントがある

そんな部品群を量産するための、新しいフォーマット(開発フロー, 関連ツール)を提供します。

まずは、WebModule の [スライド](http://uupaa.github.io/Slide/slide/WebModule/index.html) と [概要](./Overview) をご覧ください。

WebModule をベースとしたモジュールを開発する具体的な流れについては [Workflow](./Workflow)([日本語](./Workflow_ja)) を、
考え方については [Zen](./Zen) を、
WebModuleで書かれたモジュールの一覧は [List](./List) を参照してください。

## WebModule の目的

WebModule の目的は、[AMD や CommonJS](./CodePattern) のようにモジュールローダーが読み込めるようにソースコードをラップする方法を提供したり、モジュールローダーライブラリを提供することではありません。  

モジュールのメンテナンスビリティや、作成後のライフサイクルも含めた品質管理、コンテンツ作成のためのワークフローを大きく前進させる確かなソリューションと、[JavaScript の開発に有用と思われるアイデアやイディオム](./CodePattern)を提供することです。
