This entry contains guidelines on WebModule developing workflow. ( [Japanese version](./Workflow_ja) )

1. Software requirements for WebModule:
    - Mac OS X 10.9.5 and later.
    - [Homebrew](http://brew.sh/).
    - [Node.js](http://nodejs.org/) latest version.
    - JDK version 1.7 and later. (request from Closure compiler)
    - Google Chrome Browser.
    - Xcode and iOS Simulator. (bundled on Xcode) (optional)
    - [node-webkit](./node-webkit) Mac OS 64bit (optional)
    - npm modules([Plato][], [JSHint][], uupaa.compile.js)

2. Installation steps:
    - Install [Homebrew](http://brew.sh/) and [Node.js](http://nodejs.org/).

    ```sh
    $ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
    $ brew -v
    > Homebrew 0.9.5

    $ brew install node
    $ npm -v
    > 2.0.2
    ```

    - Add a NODE_PATH to your shell .rc file.

    ```sh
    $ echo 'export NODE_PATH="/usr/local/lib/node_modules"' >> ${HOME}/.zshrc
    $ source ${HOME}/.zshrc
    $ env | grep NODE_PATH
    > NODE_PATH=/usr/local/lib/node_modules
    ```

    - Install dependency npm packages.

    ```sh
    $ npm install -g plato
    $ npm install -g jshint
    $ npm install -g uupaa.compile.js
    ```

3. Clone WebModule to local your workspace(e.g. ~/workspace):

    ```sh
    $ mkdir ~/workspace
    $ cd ~/workspace
    $ git clone git@github.com:uupaa/WebModule.git
    ```

4. Create an example WebModule repository on GitHub:
    - [Creating a new repository](https://help.github.com/articles/creating-a-new-repository/)
        - (1) Select your account.
        - (2) Input [WebModule name](./ModuleName).
        - (3) Input description (optional).
        - (4) Check the box and select license.
        - (5) Click to create.

    ```
    Owner                    Repository name
    +-------------------+   +-------------------+
    | your account  (1) | / | MyExample.js  (2) |
    +-------------------+   +-------------------+

    Description (optional)
    +------------------------------------------------+
    | my first webmodule  (3)                        |
    +------------------------------------------------+

    [x] Public

    [x] Initialize this repository with a README  (4)
    +----------------------+  |  +---------------------------------+
    |                      |  |  | Add a license: MIT License  (4) |
    +----------------------+  |  +---------------------------------+

    +------------------------+
    | Create repository  (5) |
    +------------------------+
    ```

4. Clone an example WebModule repository to your local workspace:
    - Clone and change directory to it.

    ```sh
    $ pwd
    > ~/workspace

    $ git clone git@github.com:YOUR-ACCOUNT/MyExample.js.git
    $ cd MyExample.js
    ```

5. Setup WebModule:

    ```sh
    $ cd ~/workspace/MyExample.js

    $ node ../WebModule/run/setup
    >   - repositoryFullName: MyExample.js
    >   - repositoryName:     MyExample
    >   - copy source dir:    ~/workspace/WebModule/
    >   - copy target dir:    ~/workspace/MyExample.js/
    >
    >   clone:     ~/workspace/MyExample.js/lint/plato/README.md
    >   clone:     ~/workspace/MyExample.js/release/README.md
    >   clone:     ~/workspace/MyExample.js/.gitignore
    >   clone:     ~/workspace/MyExample.js/.jshintrc
    >   clone:     ~/workspace/MyExample.js/.npmignore
    >   clone:     ~/workspace/MyExample.js/.travis.yml
    >   clone:     ~/workspace/MyExample.js/index.js
    >   clone:     ~/workspace/MyExample.js/lib/MyExample.js
    >   clone:     ~/workspace/MyExample.js/test/testcase.js
    >                                       :
    >                                       :
    >   clone:     ~/workspace/MyExample.js/package.json
    >   exists:    ~/workspace/MyExample.js/README.md - overwrite it? (y/n): y
    >   overwrite: ~/workspace/MyExample.js/README.md
    >
    >   done.
    >
    >   Available next actions,
    >   `$ npm run`        # list up npm run-script
    >   `$ npm start`      # start local httpd server
    >   `$ npm run sync`   # sync scripts, install/update node modules, create test pages and minify
    ```

6. Sync WebModule/MODULE_package.json to MyExample.js/package.json:

    ```sh
    $ npm run sync
    ```

<hr />

## Improve cycle

Edit and test.

```sh
$ npm start             # start local httpd server (port 8000)

$ edit lib/MyExample.js
$ npm run hint          # run jshint
$ npm run test          # run tests

$ npm run sim           # run test on iOS Simulator
$ npm run score         # run coverage tools
```

## Commit and publish

- Update patch version.
    - [The semantic versioner for npm](https://www.npmjs.org/doc/misc/semver.html)

    ```sh
    $ npm run patch         # update patch version
    > update patch version. 0.0.0 -> 0.0.1
    ```

- Commit and publish.

    ```sh
    $ git add .
    $ git commit -m "first commit"
    $ git push
    $ npm publish
    ```
