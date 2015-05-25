モジュールを公開する前に、~/workspace/MyExample.js/README.md を更新し、概要や使い方を簡単に説明しましょう。

なお、詳細な内容は README.md に書かず GitHub/wiki に記述してください。なぜなら、README.md の内容は npm update によるサーバからの配布時に package.json に直接埋め込まれる形でユーザに配布されてしまいます。
あまりに長いと、package.json を vim などのエディタで開いた瞬間、エディタがフリーズしてしまいます。
