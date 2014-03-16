WebModule を元に作成したモジュールの package.json は以下のようになっています。

```js
{
  "name":           "uupaa.foo.js",
  "version":        "0.0.3",
  "description":    "The WebModule is module template for Mobile Web Application.",
  "url":            "https://github.com/uupaa/Foo.js",
  "keywords":       ["Foo", "util", "uupaa", "WebModule"],
  "repository": {
    "type":         "git",
    "url":          "https://github.com/uupaa/Foo.js.git"
  },
  "scripts": {
    "watch":        "node node_modules/uupaa.watch.js --verbose --action build ./lib/Foo.js",
    "build":        "node node_modules/uupaa.minify.js --module all --output ./lib/Foo.min.js --verbose --keep --pretty",
    "build-simple": "node node_modules/uupaa.minify.js --module all --output ./lib/Foo.min.js --verbose --keep --pretty --nowrap --simple",
    "build-release":"node node_modules/uupaa.minify.js --module all --output ./lib/Foo.min.js --verbose",
    "tsc":          "tsc -m commonjs -d ./alt/Foo.ts; cp -f ./alt/Foo.js ./lib/Foo.js; npm run build-simple",
    "test":         "NODE_ENV=production NODE_PATH=lib node --harmony test/index.node.js; open test/index.html",
    "lint":         "node lint/plato.js; open lint/plato/index.html"
  },
  "build": {
    "all": { "lib/Foo.js": "" },
    "node": { },
    "worker": { },
    "browser": { }
  },
  "dependencies": {
  },
  "devDependencies": {
    "uupaa.valid.js":   "",
    "uupaa.help.js":    "",
    "uupaa.task.js":    "",
    "uupaa.test.js":    "",
    "uupaa.watch.js":   "",
    "uupaa.minify.js":  ""
  },
  "lib":            "./lib/",
  "main":           "./index.js",
  "author":         "uupaa <uupaa.js@gmail.com>",
  "license":        "MIT",
  "contributors":   []
}
```