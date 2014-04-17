# for WebModule Developers

1. Install development dependency tools

    ```sh
    $ brew install node
    $ npm install -g plato
    $ npm install -g uupaa.compile.js
    ```

2. Clone Repository

    ```sh
    $ git clone git@github.com:uupaa/{{WebModuleName}}.git    # git clone git@github.com:uupaa/Foo.js.git
    ```

3. npm install

    ```sh
    $ cd {{WebModuleName}}   # cd Foo.js
    $ npm install
    ```

4. Build and Minify

    `$ npm run build`

5. Test

    `$ npm run test`

6. Lint

    `$ npm run lint`
