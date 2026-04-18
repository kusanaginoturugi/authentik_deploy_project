# authentik Deployment Notes

このディレクトリは、現在の `showway` サーバ構成に合わせた authentik 導入用のたたき台です。

前提:

- ホスト側 `nginx` が公開入口
- authentik はホスト上 Docker Compose で動かす
- ホスト側 `nginx` から `127.0.0.1:9000` へ reverse proxy する
- Docker socket は最初は渡さない

## ファイル一覧

- `compose.yml`: authentik, worker, PostgreSQL の Compose
- `.env.example`: 環境変数の雛形
- `nginx.auth.showway.biz.conf`: ホスト側 `nginx` の vhost 例

## 1. ディレクトリ準備

例:

```bash
mkdir -p /opt/authentik
cp compose.yml /opt/authentik/compose.yml
cp .env.example /opt/authentik/.env
mkdir -p /opt/authentik/data /opt/authentik/custom-templates /opt/authentik/certs
```

## 2. `.env` を埋める

最低限これを設定します。

- `PG_PASS`
- `AUTHENTIK_SECRET_KEY`

生成例:

```bash
openssl rand -base64 36 | tr -d '\n'
openssl rand -base64 60 | tr -d '\n'
```

必要なら `AUTHENTIK_BOOTSTRAP_EMAIL` と `AUTHENTIK_BOOTSTRAP_PASSWORD` も入れます。

## 3. 起動

```bash
cd /opt/authentik
docker compose pull
docker compose up -d
```

確認:

```bash
docker compose ps
docker compose logs --tail=100 server worker postgresql
```

## 4. ホスト nginx へ組み込む

- `auth.showway.biz` の DNS をホストへ向ける
- `nginx.auth.showway.biz.conf` をホスト側の `sites-available` へ置く
- `sites-enabled` へ symlink
- `certbot --nginx -d auth.showway.biz`
- `nginx -t && systemctl reload nginx`

## 5. 初回アクセス

ブラウザで次へアクセス:

```text
https://auth.showway.biz/if/flow/initial-setup/
```

末尾の `/` は必要です。

## 6. この構成での判断

- 公式の Docker Compose 導入をベースにしている
- 2026-04-18 時点の公式 compose は `server`, `worker`, `postgresql` 構成で、Redis は含まれない
- 公式 compose は worker に Docker socket を渡すが、この雛形では意図的に外している
- Outpost 自動管理が必要になったら、Docker socket 共有か socket proxy を後で検討する

## 7. 導入後の次ステップ

- 管理者アカウントの初期設定
- SMTP テスト
- 最初の Application / Provider 作成
- 既存 BASIC 認証サイトを順次 authentik へ置換

## 参考

- Docker Compose installation: https://docs.goauthentik.io/install-config/install/docker-compose/
- Reverse proxy: https://docs.goauthentik.io/install-config/reverse-proxy/
- Configuration: https://docs.goauthentik.io/install-config/configuration/
- Email: https://docs.goauthentik.io/install-config/email/
