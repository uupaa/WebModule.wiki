- [v0.5.33](https://github.com/uupaa/WebModule/commit/e2986532799a719a8deebca3c2214137957b8bba)
  - Electron のサポートを開始しました。Electron で true になるグローバル変数 GLOBAL.IN_EL を追加しました
  - GLOBAL.IN_xxx 系のコードを[読み解くためのページ](https://github.com/uupaa/WebModule/wiki/EnvironmentDetection) を追加しました

- [v0.5.25](https://github.com/uupaa/WebModule/tree/5f234b7f6ec5282a5c15462ba3e79f920119ebf8)
  - 名前空間のサポート、グローバル空間へのエクスポート機能を追加しました
    - GLOBAL.WebModule.publish = true; を実行してからモジュール Foo を読み込むと、GLOBAL.WebModule.Foo の他に GLOBAL.Foo が生成されます
    - GLOBAL.WebModule.publish の初期値は false です。

- [v0.5.24](https://github.com/uupaa/WebModule/tree/ef18318fdc376bc73456dc7d644c3bfcdce6e06c)
  - 環境により `npm run sum` で iOS シミュレータが起動しない不具合を修正しました

- [v0.5.23](https://github.com/uupaa/WebModule/tree/8673851d093f56a58692277f1c20c6cf73479040)
  - テストランナーにテスト成功で 🍺 を、失敗で 👻 を表示する機能を追加しました