モジュールの作成がひと通り終わったら、モジュールの静的解析を行いコードの品質を明確にします。

[`npm run score`](./npm-run-scripts#npm-run-score) でコードの複雑度や品質をチェックするツールが起動し、結果がブラウザに表示されます。

![](http://gyazo.com/cf9fa5f8746e9045edecd989d43669bf.png)

- lint erros をゼロにし、Average Maintainability は65点以上を目指して下さい

- ESLint のチェックを緩和するには、 .eslintrc を修正してください

- 問題が発覚した場合は、コードを修正 → [`npm run lint`](./npm-run-scripts#npm-run-lint) → [`npm t`](./npm-run-scripts#npm-run-test) を繰り返し、動作をチェックしつつ修正していきます。  
    問題があらかた片付いたら、再度 [`npm run score`](./npm-run-scripts#npm-run-score) を実施してください


## npm run lint と npm run score の違い

`npm run lint` と `npm run score` は起動するツールが異なるほかにも、以下の違いがあります。

- `npm run lint` コマンドを実行すると、[ESLint][] によるテストが行われます。
    - eslint の結果は履歴に残りません。
- `npm run score` コマンドを実行すると、[ESLint][] と [Plato][] による静的解析が行われ、スコアをブラウザに表示します。
    - Plato の結果は履歴に残ります。

`npm run score` は履歴を生成するため、あまり頻繁に起動しないほうがよいでしょう。


[ESLint]: http://eslint.org/
[Plato]: https://github.com/es-analysis/plato

