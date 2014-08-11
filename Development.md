# for WebModule Developers

## Initialize

1. Install [Homebrew](http://brew.sh/) and [Node.js](http://nodejs.org/).

    ```sh
    $ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
    $ brew -v

    > Homebrew 0.9.5

    $ brew install node
    $ npm -v

    > 1.4.6
    ```

2. Add a NODE_PATH.

    ```sh
    $ echo 'export NODE_PATH="/usr/local/lib/node_modules"' >> ${HOME}/.zshrc

    $ source ${HOME}/.zshrc
    $ env | grep NODE_PATH

    > NODE_PATH=/usr/local/lib/node_modules
    ```

3. Install dependency npm modules.

    ```sh
    $ npm install -g plato
    $ npm install -g jshint
    $ npm install -g http-server
    $ npm install -g uupaa.compile.js
    ```

## Create or Clone WebModule repository

Create

TBD

Clone

```sh
$ git clone git@github.com:uupaa/{{WebModuleName}}.js.git
$ cd {{WebModuleName}}.js
```

## Install dependency modules, Build, Make test pages

```sh
$ npm run init        # npm update
                      # npm run build
                      # npm run test-page
```

## Improvement

```sh
# edit lib/{{WebModuleName}}.js

$ npm run hint        # run jshint lib/*.js
$ npm run test        # npm test/index.node.js
                      # open test/index.html
$ npm run test-sim    # run MobileSafari on iOS Simulator
```

## Coverage

```sh
$ npm run lint        # run coverage tools
```

## Update package.json version

[The semantic versioner for npm](https://www.npmjs.org/doc/misc/semver.html)

```sh
$ npm run vup         # update patch version

> update patch version. 0.0.1 -> 0.0.2
```

## Publish

```sh
$ git add .
$ git commit -m "message"
$ git push

$ npm publish
```