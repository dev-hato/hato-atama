# hato-atama

[hato-atama](https://hato-atama.an.r.appspot.com/)は、使える回数を制限した短縮URLを発行します。
HTTPまたはHTTPSのURLを入力し、必要に応じて短縮URLの末尾を英数字で指定して「変換」を押します。

画面から作成したリンクは3回まで使えます。4回目以降は404を返します。
リンクのプレビューなど、自動アクセスでも転送されると1回分を消費します。

## 使用回数を指定する

回数を変えるときは、[API](server/main.go)に直接リクエストします。
次の例では、ローカル環境で1回だけ使えるリンクを作成します。

```sh
curl -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/","count":1}' \
  http://localhost:8082/api/create
```

成功すると、HTTP 201で返るJSONの`hash`に短縮キーが入ります。
`http://localhost:8082/l/<短縮キー>`を開くと、残り回数を減らしてから転送します。
`count`を省略するか0以下にすると既定の回数を使います。[上限](server/settings/settings.go)を超えると発行できません。

## ローカルで動かす

リポジトリのルートでDocker Composeを実行します。
開発中はGoサーバーとElmの変更を自動で反映できます。

```sh
docker compose -f compose.yml -f dev.base.compose.yml -f dev.compose.yml up --build --watch
```

App Engine向けのビルドをローカルで確認するときは、代わりに次を実行します。

```sh
docker compose -f compose.yml -f staging.compose.yml up --build
```

いずれも[Datastoreエミュレーター](gcp/datastore/README.md)を使用します。
[.env](.env)の既定値では、画面は`http://localhost:8080/`、APIは`http://localhost:8082/`です。
イメージをブランチごとに分ける場合は、起動前に`TAG_NAME`を設定します。
既定値は`latest`です。

```sh
export TAG_NAME="$(git branch --show-current | sed 's:/:-:g;s/^master$/latest/')"
```

## 変更を検証する

コミット前の認証情報の検査には、[pre-commit](https://pre-commit.com/)を導入し、ルートで`pre-commit install`を実行します。

Goのテストは`go test ./...`で実行します。
フロントエンドは`npm --prefix frontend ci`の後に`npm --prefix frontend run build`で本番用にビルドします。
短縮URLの発行から利用回数の上限までを確認するには、[Cypressの実行手順](test/e2e/README.md)を参照してください。

## 依存関係を更新する

[release](.github/workflows/release.yml)の`update-package`ジョブが各設定とロックファイルを同期します。
差分があれば`actions-diff-pr-management`が修正PRを作成します。
先に修正PRを元のブランチへマージし、同期後のCIを確認してから元のPRを取り込みます。

**Node.js** は[frontend/Dockerfile](frontend/Dockerfile)の`base`ステージが基準です。
実コンテナのバージョンをルート、`frontend`、`test/e2e`の`.node-version`と`engines.node`に反映します。
`engines.node`ではDependabotの実行環境も許可します。Node.jsの設定だけが先に変わらないよう、RenovateとDependabotでは基準のDockerイメージを更新します。

**Elm** は[frontend/package.json](frontend/package.json)の`elm`からコンパイラのバージョンを取り出し、[elm.json](frontend/elm.json)に反映します。

**ESLintとtextlint** は、プラグインやルールを含めて個別の自動更新から除外しています。
Super-Linterに同梱されるものは同梱版に合わせます。それ以外は同梱版の変更時や互換性が失われたときに対応する安定版を選び、Git参照は維持します。
Gitleaksは[update-gitleaks](.github/workflows/update-gitleaks.yml)で同梱版に合わせます。

**Go** は[サーバーのDockerイメージ](server/Dockerfile)と[App Engineの設定](app.yaml)を基準に管理します。
