# Redmine を authentik 管理下に置く手順

このドキュメントは、`redmine.showway.biz` の BASIC 認証を `authentik` に置き換え、その後 Redmine 本体ログインを `OIDC` 化するための作業手順です。

## 1. 現在の構成

対象:

- URL: `https://redmine.showway.biz/`
- Redmine: `6.1.2.devel`
- Ruby: `3.4.7`
- Rails: `8.1.2`
- DB: `SQLite`
- Plugin: なし
- Redmine 実行場所: `showway` コンテナ内
- Redmine path: `/home/ubuntu/redmine`
- Redmine 起動: systemd `redmine.service`
- Redmine upstream: `192.168.3.248:3030`
- 公開入口: showway.biz ホスト側 `nginx`
- authentik: `https://auth.showway.biz/`
- authentik upstream: `127.0.0.1:9000`

現状の入口:

```text
browser
  -> host nginx
  -> BASIC auth
  -> showway container:3030
  -> Redmine
```

目標:

```text
browser
  -> host nginx
  -> authentik forward auth
  -> showway container:3030
  -> Redmine
```

さらに次段階で:

```text
Redmine login
  -> authentik OAuth2/OIDC
  -> Redmine user
```

## 2. 作業方針

二段階で進める。

1. BASIC 認証を `authentik Proxy Provider` の forward auth に置き換える
2. Redmine に `redmine_oidc` plugin を入れて、Redmine 本体ログインを authentik OIDC に寄せる

まずは 1 だけを実施する。2 は Redmine plugin を入れるため、DB バックアップと切り戻し手順を用意してから実施する。

## 3. 事前確認

ホスト側で確認する。

```bash
curl -vk https://auth.showway.biz/
curl -vk http://127.0.0.1:9000/
```

Redmine 側で確認する。

```bash
curl -vk https://redmine.showway.biz/
curl -vk http://192.168.3.248:3030/
```

nginx 設定確認:

```bash
sudo nginx -t
```

Redmine service 確認:

```bash
systemctl status redmine.service
```

## 4. 第 1 段階: BASIC 認証を authentik forward auth に置換

### 4.1 authentik Provider を作る

`Applications -> Providers -> Create`

- Type: `Proxy Provider`
- Mode: `Forward auth (single application)`
- Name: `redmine-forward-auth`
- Authorization flow: `default-provider-authorization-implicit-consent`
- External host: `https://redmine.showway.biz`
- Token validity: 例 `hours=24`

アクセス制御をグループで絞る場合は、この Provider または Application 側の policy binding で許可グループを設定する。

例:

- `showway-admins`
- `redmine-users`

### 4.2 authentik Application を作る

`Applications -> Applications -> Create`

- Name: `redmine`
- Slug: `redmine`
- Provider: `redmine-forward-auth`

### 4.3 Embedded Outpost に Application を追加する

`Applications -> Outposts -> authentik Embedded Outpost -> Edit`

- `redmine` を selected applications に追加する

ここが抜けると、`/outpost.goauthentik.io/auth/nginx` が `404` になり、nginx 側では `auth request unexpected status: 404` になる。

### 4.4 nginx 設定を変更する

対象:

```text
/etc/nginx/sites-enabled/redmine.conf
```

現在の BASIC 認証を削除する。

```nginx
auth_basic           "closed site";
auth_basic_user_file /etc/nginx/.htpasswd;
```

置き換え後の設定例:

```nginx
upstream redmine_app {
    server 192.168.3.248:3030;
}

server {
    server_name redmine.showway.biz;

    auth_request /outpost.goauthentik.io/auth/nginx;
    error_page 401 = @goauthentik_proxy_signin;

    auth_request_set $auth_cookie $upstream_http_set_cookie;
    add_header Set-Cookie $auth_cookie;

    auth_request_set $authentik_username $upstream_http_x_authentik_username;
    auth_request_set $authentik_groups $upstream_http_x_authentik_groups;
    auth_request_set $authentik_email $upstream_http_x_authentik_email;
    auth_request_set $authentik_name $upstream_http_x_authentik_name;
    auth_request_set $authentik_uid $upstream_http_x_authentik_uid;

    root /home/ubuntu/redmine/public;

    try_files $uri $uri/index.html @redmine_app;

    location @redmine_app {
        proxy_pass http://redmine_app;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Ssl on;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;

        proxy_set_header X-authentik-username $authentik_username;
        proxy_set_header X-authentik-groups $authentik_groups;
        proxy_set_header X-authentik-email $authentik_email;
        proxy_set_header X-authentik-name $authentik_name;
        proxy_set_header X-authentik-uid $authentik_uid;

        proxy_redirect off;
    }

    location /outpost.goauthentik.io {
        auth_request off;

        proxy_pass http://127.0.0.1:9000/outpost.goauthentik.io;
        proxy_set_header Host $host;
        proxy_set_header X-Original-URL $scheme://$http_host$request_uri;

        auth_request_set $auth_cookie $upstream_http_set_cookie;
        add_header Set-Cookie $auth_cookie;

        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
    }

    location @goauthentik_proxy_signin {
        internal;
        add_header Set-Cookie $auth_cookie;
        # nginx 標準変数には $escaped_request_uri が無いため $request_uri を使う
        return 302 /outpost.goauthentik.io/start?rd=$scheme://$http_host$request_uri;
    }

    error_page 500 502 503 504 /500.html;
    client_max_body_size 4G;
    keepalive_timeout 10;

    access_log /var/log/nginx/redmine/access.log;
    error_log  /var/log/nginx/redmine/error.log;

    listen 443 ssl http2;
    ssl_certificate /etc/letsencrypt/live/redmine.showway.biz/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/redmine.showway.biz/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
    if ($host = redmine.showway.biz) {
        return 301 https://$host$request_uri;
    }

    server_name redmine.showway.biz;
    listen 80;
    return 404;
}
```

### 4.5 反映

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 4.6 動作確認

Outpost ping:

```bash
curl -vk https://redmine.showway.biz/outpost.goauthentik.io/ping
```

期待値:

- `204`

auth endpoint:

```bash
curl -vk https://redmine.showway.biz/outpost.goauthentik.io/auth/nginx
```

期待値:

- `404` ではない
- 未認証なら `401`
- 認証済み cookie があれば `200`

ブラウザ確認:

1. private window で `https://redmine.showway.biz/` を開く
2. BASIC 認証ダイアログが出ない
3. authentik にリダイレクトされる
4. authentik ログイン後に Redmine へ戻る
5. Redmine 自体のログイン画面が出る場合は、この段階では正常

## 5. 第 1 段階の切り戻し

問題が出た場合は、nginx 設定を戻す。

1. `auth_request` 関連を削除
2. `/outpost.goauthentik.io` location を削除
3. `@goauthentik_proxy_signin` location を削除
4. BASIC 認証を戻す

```nginx
auth_basic           "closed site";
auth_basic_user_file /etc/nginx/.htpasswd;
```

反映:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 6. 第 2 段階: Redmine 本体ログインを OIDC 化する

第 2 段階では、Redmine に `redmine_oidc` plugin を入れる。

採用理由:

- Redmine 6.x 対応
- OIDC Discovery 対応
- 既存ユーザーとの email matching がある
- OIDC link を DB に持ち、issuer + subject ID で再ログインできる
- 管理画面で OIDC link を確認・解除できる
- auto-registration を無効にして安全に始められる

初回は以下の安全側設定にする。

- Email Matching: enabled
- Auto-registration: disabled
- Auto-login with OIDC: disabled
- Prefer OIDC login: disabled または enabled でも local login fallback は残す
- Redmine local login: 残す

既存ユーザー連携では、Redmine の `ログインID` ではなくメールアドレスを合わせる。
Redmine の `ログインID` をメールアドレスへ変更する必要はない。

### 6.1 Redmine のバックアップ

SQLite なので、DB バックアップ時は Redmine を止めるのが安全。

showway コンテナ内:

```bash
sudo systemctl stop redmine.service
cd /home/ubuntu/redmine
cp db/*.sqlite3 /home/ubuntu/redmine-db-backup-$(date +%Y%m%d-%H%M%S).sqlite3
tar czf /home/ubuntu/redmine-files-backup-$(date +%Y%m%d-%H%M%S).tar.gz files
sudo systemctl start redmine.service
```

DB ファイル名は環境によって異なるため、事前に `config/database.yml` を確認する。

```bash
cd /home/ubuntu/redmine
sed -n '1,120p' config/database.yml
```

### 6.2 plugin を導入する

showway コンテナ内:

```bash
cd /home/ubuntu/redmine/plugins
git clone https://github.com/enricohuang/redmine_oidc.git

cd /home/ubuntu/redmine
bundle install
RAILS_ENV=production bundle exec rake redmine:plugins:migrate
sudo systemctl restart redmine.service
```

起動確認:

```bash
systemctl status redmine.service
tail -n 100 /home/ubuntu/redmine/log/production.log
```

### 6.3 authentik に OAuth2/OIDC Provider を作る

`Applications -> Providers -> Create`

- Type: `OAuth2/OpenID Provider`
- Name: `redmine-oidc`
- Client type: `Confidential`
- Authorization flow: `default-provider-authorization-implicit-consent`
- Redirect URI:

```text
https://redmine.showway.biz/oidc/callback
```

Scopes では、利用可能なスコープから以下 3 つを選択済みにする。

- `authentik default OAuth Mapping: OpenID 'openid'`
- `authentik default OAuth Mapping: OpenID 'email'`
- `authentik default OAuth Mapping: OpenID 'profile'`

authentik の Provider 画面では「この Provider が許可する scope mapping」を選ぶ。
Redmine plugin 側では、同じ scope を名前だけでスペース区切り指定する。

```text
openid email profile
```

`openid` は OIDC ログインとして必須。`email` は Redmine の既存ユーザーとメールアドレスで照合するために使う。
`profile` はユーザー名や表示名などの基本プロフィール情報を受け取るために使う。

Subject mode は、後から変えない。Redmine 側の OIDC link は subject ID に依存するため。

作成後、Provider の詳細または編集画面で以下を確認する。

- Client ID
- Client Secret

`Client ID` は Provider の概要画面で確認できる。`Client Secret` は概要画面には表示されないため、
Provider の編集ボタンをクリックして編集画面で確認する。

これらは Redmine 側の plugin 設定で使う。手順書や Git には平文で残さない。

### 6.4 authentik Application を作る

`Applications -> Applications -> Create`

- Name: `redmine-oidc`
- Slug: `redmine-oidc`
- Provider: `redmine-oidc`

Application は Provider を authentik のアプリ一覧に表示し、起動 URL や policy binding
と結びつけるための設定。Client ID と Client Secret は Application ではなく Provider 側で確認する。

### 6.5 Redmine plugin を設定する

Redmine 管理画面:

`Administration -> Plugins -> Redmine OIDC -> Configure`

設定:

- Issuer URL: `https://auth.showway.biz/application/o/redmine-oidc/`
- Client ID: authentik の `redmine-oidc` Provider の Client ID
- Client Secret: authentik の `redmine-oidc` Provider の Client Secret
- Scopes: `openid email profile`
- Login Button Label: `Sign in with authentik`
- Auto-login with OIDC: disabled
- Prefer OIDC login: disabled
- Auto-registration: disabled
- Email Matching: enabled

authentik の issuer URL は Provider 詳細または discovery endpoint で確認する。

```bash
curl -s https://auth.showway.biz/application/o/redmine-oidc/.well-known/openid-configuration
```

`issuer` の値と Redmine plugin の Issuer URL を一致させる。

### 6.6 Redmine OIDC の動作確認

1. Redmine にローカル管理者でログインする
2. 自分の Redmine user の email と authentik user の email が一致していることを確認する
3. Redmine からログアウトする
4. Redmine login 画面の OIDC ボタンを押す
5. authentik にリダイレクトされる
6. authentik ログイン後、Redmine に戻る
7. 既存 Redmine user としてログインできる

確認ポイント:

- Redmine の `ログインID` は既存値のままでよい
- Redmine の通常ログインでメールアドレスログインできなくても、OIDC 連携とは別問題
- 新規ユーザーが勝手に作られていない
- 管理者権限が維持されている
- Redmine の通常ログインでも入れる
- `production.log` に OIDC callback error がない

### 6.7 安定後に変更してよい設定

OIDC ログインが安定した後に検討する。

- `Prefer OIDC login`: enabled
- `Auto-login with OIDC`: enabled
- `Auto-registration`: 必要な場合のみ enabled

`Auto-login with OIDC` を有効化する場合は、緊急用 local login URL を必ず控える。

```text
https://redmine.showway.biz/login?local_login=1
```

## 7. 第 2 段階の切り戻し

Redmine local login が残っている場合:

1. local admin でログイン
2. `Administration -> Plugins -> Redmine OIDC -> Configure`
3. OIDC login / auto-login を無効化
4. Redmine restart

plugin 自体を外す場合:

```bash
cd /home/ubuntu/redmine
RAILS_ENV=production bundle exec rake redmine:plugins:migrate NAME=redmine_oidc VERSION=0
sudo systemctl stop redmine.service
rm -rf plugins/redmine_oidc
bundle install
sudo systemctl start redmine.service
```

DB を作業前に戻す場合は、Redmine を停止してから SQLite DB をバックアップから戻す。

## 8. 注意点

- 第 1 段階の forward auth は Redmine 本体ユーザーとは連携しない
- 第 1 段階では authentik ログイン後に Redmine ログインが出る二重ログインになる可能性がある
- 第 2 段階では Redmine の user email と authentik の email を合わせる
- auto-registration は最初は無効にする
- SQLite のため、DB バックアップは Redmine 停止中に取る
- OIDC subject mode は運用開始後に変更しない
- Redmine local admin login は、SSO 安定まで必ず残す

## 9. 参考

- `redmine_oidc`: https://github.com/enricohuang/redmine_oidc
- Redmine plugin page: https://www.redmine.org/plugins/redmine_oidc
- authentik forward auth 既存手順: `authentik-forward-auth-rails.md`
