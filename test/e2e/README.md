# Cypressで短縮URLの動作を確認する

[ローカル環境](../../README.md)を起動し、別の端末でリポジトリのルートから実行します。
ポートを変えた場合は、`API_HOST`にフロントエンドのURLを指定してください。

```sh
cd test/e2e
npm ci
npm test -- --expose API_HOST=http://localhost:8080/ --browser electron
```

[基本テスト](cypress/e2e/mini/mini_spec.cy.js)では、画面から短縮URLを作り、3回は転送先で200を、4回目は404を受け取ることを確認します。
このテストは実際にリンクを発行して回数を消費します。

## CIの実行範囲

[releaseワークフロー](../../.github/workflows/release.yml)では、開発用とステージング用のCompose環境で検証します。
App Engineにデプロイした場合は、その実行で作成したバージョンのURLも使います。

[mini](../../scripts/release/run_mini_test.sh)は`cypress/e2e/mini/*.cy.js`だけを実行します。
[all](../../scripts/release/run_all_test.sh)は対象を絞らず、miniも含めて実行します。
App Engineでのallは、`master`へのpush後、トラフィックを切り替える前に実行します。

[共通スクリプト](../../scripts/release/run_cypress.sh)はCypressが失敗すると5秒待って再試行します。
初回を含めて4回失敗するとジョブも失敗します。`npm ci`は再試行の対象外です。
