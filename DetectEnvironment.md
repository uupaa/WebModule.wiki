| object                | Browser   | Worker    | Node.js   | Electron WebPage | ElectronMain |
|-----------------------|-----------|-----------|-----------| -----------------|--------------|
| typeof window         | object    | undefined | undefined | object           | undefined    |
| typeof self           | object    | object    | undefined | object           | undefined    |
| typeof global         | undefined | undefined | object    | object           | object       |
| typeof GLOBAL         | undefined | undefined | object    | object           | object       |
| typeof document       | object    | undefined | undefined | object           | undefined    |
| typeof WorkerLocation | undefined | object    | undefined | undefined        | undefined    |
| typeof WebView        | undefined | undefined | undefined | function (native)| undefined    |
| typeof __dirname      | undefined | undefined | undefined | string           | string       |
| typeof __filename     | undefined | undefined | undefined | string           | string       |
