# for WebModule Developers

1. Install Node.js

    ```sh
    $ brew install node
    ```

2. Set NODE_PATH

    ```sh 
    # for Mac user

    export NODE_PATH="/usr/local/lib/node_modules"
    ```

3. Install development dependency tools

    ```sh
    $ npm install -g plato
    $ npm install -g jshint
    $ npm install -g http-server
    $ npm install -g uupaa.compile.js
    ```

2. Clone WebModule Repository

    ```sh
    $ git clone git@github.com....git    # git clone git@github.com:uupaa/Foo.js.git
    $ cd {{MyWebModule}}                 # cd Foo.js
    ```

3. npm install

    ```sh
    $ npm install
    ```

4. Build and Minify

    ```sh
    $ npm run build
    ```

5. Test
    
    ```sh
    $ npm run test-page   # at first time. build test/index.html, test/index.node.js 
    $ npm run test        # at every time. open test/index.html, test/index.node.js
    $ npm run test-sim    # at sometimes. run iOS Simulator
    ```

6. Check and Lint

    ```sh
    $ npm run hint       # run jshint lib/*.js 
    $ npm run lint       # run coverage tools
    ```


Easy to run

```sh
npm install; npm run build; npm run test-page; npm run test;
```
