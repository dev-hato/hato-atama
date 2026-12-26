# Datastoreエミュレーター

[ローカル環境](../../README.md)では、[Compose](../../compose.yml)の`gcloud_datastore`が短縮キー、転送先、残り回数を保存します。
Goサーバーは`DATASTORE_EMULATOR_HOST`を使ってコンテナ間で接続します。
エミュレーターのポートはホストに公開していません。

サーバーが起動待ちのままなら、`docker compose logs gcloud_datastore`で起動ログを確認します。
[起動スクリプト](start.sh)の待ち受けポートと[ヘルスチェック](healthcheck.sh)には、どちらも[.env](../../.env)の`GCLOUD_DATASOURCE_PORT`を使います。

データは`/opt/data`の匿名ボリュームに保存します。
`docker compose down`後に起動し直すと、以前のボリュームは自動では再利用されません。

参考にした記事は[Cloud Datastoreのローカル環境構築](https://sunday-morning.app/posts/2020-01-12-cloud-datastore-local-docker)です。
