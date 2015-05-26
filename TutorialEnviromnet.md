チュートリアル環境について

この wiki エントリでは、以下のディレクトリや開発環境が存在するものとしてチュートリアルを行っています。
実際のユーザ環境と異なる場合は、随時読み替えてください。

- `~/workspace` 以下に作業環境が存在する
- `~/workspace/WebModule` に https://github.com/uupaa/WebModule のクローンが設置されている
- ユーザがチュートリアル中に作成した MyExample.js モジュールが `~/workspace/MyExample.js` に存在する 



```sh
$ mkdir ~/workspace
$ cd workspace
$ git clone git@github.com:uupaa/WebModule.git
```

```sh
$ tree ~/workspace -d

├── MyExample.js
│   ├── lib
│   ├── lint
    │   └── plato
│   ├── node_modules
│   │   └── ...
│   ├── release
│   └── test
│       └── template
└── WebModule
    ├── alt
    ├── bin
    ├── lib
    ├── lint
    │   └── plato
    ├── release
    ├── run
    └── test
        └── template
```