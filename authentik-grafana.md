# Grafana を authentik 管理下に置く手順

このドキュメントは、`grafana.showway.biz` を `authentik` 経由で利用できるようにするための作業手順です。

## 1. 方針

Grafana では、認証の寄せ方が 2 つある。

1. `authentik Proxy Provider` の forward auth で Grafana の前段を保護する
2. Grafana の `Generic OAuth` で Grafana 本体ログインを authentik OIDC に寄せる

まずは 1 だけを実施するのが安全。Grafana 自体のユーザー、権限、管理者ログインはそのまま残る。

1 の状態では、以下のような二段ログインになる可能性がある。

```text
browser
  -> authentik login
  -> Grafana login
```

Grafana のログインも authentik に統合したい場合は、後で 2 を実施する。

## 2. 現在の構成確認

ホスト側で確認する。

```bash
curl -vk https://grafana.showway.biz/
curl -vk http://127.0.0.1:9000/
sudo nginx -t
```

Grafana の upstream を確認する。

```bash
sudo grep -R "grafana.showway.biz\|proxy_pass" /etc/nginx/sites-available /etc/nginx/sites-enabled
```

以降の nginx 例では Grafana upstream を `127.0.0.1:3000` として書く。
実環境の `proxy_pass` が違う場合は、その値に置き換える。

## 3. 第 1 段階: Grafana の前段を authentik forward auth にする

### 3.1 authentik Provider を作る

`Applications -> Providers -> Create`

- Type: `Proxy Provider`
- Mode: `Forward auth (single application)`
- Name: `grafana-forward-auth`
- Authorization flow: `default-provider-authorization-implicit-consent`
- External host: `https://grafana.showway.biz`
- Token validity: 例 `hours=24`

アクセス制御をグループで絞る場合は、この Provider または Application 側の policy binding で許可グループを設定する。

例:

- `showway-admins`
- `grafana-users`

### 3.2 authentik Application を作る

`Applications -> Applications -> Create`

- Name: `grafana`
- Slug: `grafana`
- Provider: `grafana-forward-auth`

### 3.3 Embedded Outpost に Application を追加する

`Applications -> Outposts -> authentik Embedded Outpost -> Edit`

- `grafana` を selected applications に追加する

ここが抜けると、`/outpost.goauthentik.io/auth/nginx` が `404` になり、nginx 側では `auth request unexpected status: 404` になる。

### 3.4 nginx 設定を変更する

既存の `grafana.showway.biz` vhost から BASIC 認証があれば削除し、`auth_request` を追加する。

例:

```nginx
upstream grafana_app {
    server 127.0.0.1:3000;
}

server {
    server_name grafana.showway.biz;

    location / {
        auth_request /outpost.goauthentik.io/auth/nginx;
        error_page 401 = @goauthentik_proxy_signin;

        auth_request_set $auth_cookie $upstream_http_set_cookie;
        add_header Set-Cookie $auth_cookie;

        auth_request_set $authentik_username $upstream_http_x_authentik_username;
        auth_request_set $authentik_groups $upstream_http_x_authentik_groups;
        auth_request_set $authentik_email $upstream_http_x_authentik_email;
        auth_request_set $authentik_name $upstream_http_x_authentik_name;
        auth_request_set $authentik_uid $upstream_http_x_authentik_uid;

        proxy_pass http://grafana_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-authentik-username $authentik_username;
        proxy_set_header X-authentik-groups $authentik_groups;
        proxy_set_header X-authentik-email $authentik_email;
        proxy_set_header X-authentik-name $authentik_name;
        proxy_set_header X-authentik-uid $authentik_uid;
        proxy_redirect off;
    }

    location /outpost.goauthentik.io {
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
        return 302 /outpost.goauthentik.io/start?rd=$scheme://$http_host$request_uri;
    }

    listen 443 ssl http2;
    ssl_certificate /etc/letsencrypt/live/grafana.showway.biz/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/grafana.showway.biz/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
    if ($host = grafana.showway.biz) {
        return 301 https://$host$request_uri;
    }

    server_name grafana.showway.biz;
    listen 80;
    return 404;
}
```

### 3.5 反映する

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 3.6 動作確認

```bash
curl -vk https://grafana.showway.biz/outpost.goauthentik.io/ping
curl -vk https://grafana.showway.biz/outpost.goauthentik.io/auth/nginx
```

期待値:

- `/outpost.goauthentik.io/ping` は `204`
- `/outpost.goauthentik.io/auth/nginx` は `404` ではない
- 未認証なら `401`
- 認証済み cookie があれば `200`

ブラウザでは、未認証状態で `https://grafana.showway.biz/` にアクセスし、authentik へリダイレクトされることを確認する。

## 4. 第 2 段階: Grafana 本体ログインも authentik に寄せる

Grafana のログイン画面でも authentik を使いたい場合は、Grafana の `Generic OAuth` を設定する。

この段階では Grafana 設定ファイルを変更するため、先に Grafana の管理者ログイン手段と設定ファイルのバックアップを確保する。

### 4.1 authentik に OAuth2/OIDC Provider を作る

`Applications -> Providers -> Create`

- Type: `OAuth2/OpenID Provider`
- Name: `grafana-oidc`
- Client type: `Confidential`
- Authorization flow: `default-provider-authorization-implicit-consent`
- Redirect URI:

```text
https://grafana.showway.biz/login/generic_oauth
```

Scopes では、利用可能なスコープから以下 3 つを選択済みにする。

- `authentik default OAuth Mapping: OpenID 'openid'`
- `authentik default OAuth Mapping: OpenID 'email'`
- `authentik default OAuth Mapping: OpenID 'profile'`

Grafana 側では、同じ scope を名前だけでスペース区切り指定する。

```text
openid email profile
```

作成後、Provider の詳細または編集画面で以下を確認する。

- Client ID
- Client Secret

`Client ID` は Provider の概要画面で確認できる。`Client Secret` は概要画面には表示されないため、
Provider の編集ボタンをクリックして編集画面で確認する。

issuer と endpoint は discovery endpoint で確認できる。

```bash
curl -s https://auth.showway.biz/application/o/grafana-oidc/.well-known/openid-configuration
```

### 4.2 authentik Application を作る

`Applications -> Applications -> Create`

- Name: `grafana-oidc`
- Slug: `grafana-oidc`
- Provider: `grafana-oidc`

Application は Provider を authentik のアプリ一覧に表示し、起動 URL や policy binding と結びつけるための設定。
Client ID と Client Secret は Application ではなく Provider 側で確認する。

### 4.3 Grafana を設定する

`grafana.ini` または環境変数で `Generic OAuth` を有効化する。

`grafana.ini` の例:

```ini
[server]
root_url = https://grafana.showway.biz/

[auth.generic_oauth]
enabled = true
name = authentik
allow_sign_up = true
client_id = <authentik Provider の Client ID>
client_secret = <authentik Provider の Client Secret>
scopes = openid email profile
auth_url = https://auth.showway.biz/application/o/authorize/
token_url = https://auth.showway.biz/application/o/token/
api_url = https://auth.showway.biz/application/o/userinfo/
login_attribute_path = preferred_username
name_attribute_path = name
email_attribute_path = email
```

`auth_url`, `token_url`, `api_url` は authentik の discovery endpoint に出る値と一致させる。

`client_secret` は Git に残さない。環境変数で設定できる構成なら環境変数を使う。

Grafana を再起動する。

```bash
sudo systemctl restart grafana-server
```

Docker Compose の場合は、実際の compose 配置に合わせて再起動する。

```bash
docker compose restart grafana
```

### 4.4 Grafana OIDC の動作確認

1. Grafana のローカル管理者ログイン手段を残しておく
2. `https://grafana.showway.biz/login` を開く
3. `Sign in with authentik` または `authentik` のログインボタンを押す
4. authentik にリダイレクトされる
5. authentik ログイン後、Grafana に戻る
6. 期待する Grafana user としてログインできる

確認ポイント:

- Grafana に意図しない別ユーザーが作られていない
- 管理者権限が必要なユーザーで維持されている
- Grafana のローカル管理者ログイン手段が残っている
- Grafana log に OAuth callback error がない

## 5. Grafana の Auth Proxy は別案

Grafana には `auth.proxy` もある。nginx が `X-WEBAUTH-USER` のようなヘッダーを渡し、Grafana がそのヘッダーを信頼してログインする方式。

ただし、この方式は Grafana がリバースプロキシから来たヘッダーを信頼するため、以下を正しく設定する必要がある。

- Grafana 側の `auth.proxy` を有効化する
- `header_name` を nginx が渡すヘッダー名に合わせる
- `whitelist` で信頼する nginx の IP を絞る
- 外部から同名ヘッダーを直接 Grafana に送れない構成にする

showway の構成では、まず forward auth で前段保護し、Grafana 本体ログインを統合したくなったら `Generic OAuth` を使う方が分かりやすい。

## 6. 切り戻し

第 1 段階の切り戻し:

1. nginx vhost から `auth_request` を削除する
2. `/outpost.goauthentik.io` location を削除する
3. `@goauthentik_proxy_signin` location を削除する
4. 必要なら BASIC 認証を戻す
5. `sudo nginx -t`
6. `sudo systemctl reload nginx`

第 2 段階の切り戻し:

1. Grafana の `auth.generic_oauth` を無効化する
2. Grafana を再起動する
3. ローカル管理者ログインで入れることを確認する

## 7. 参考

- Grafana Generic OAuth: https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/generic-oauth/
- Grafana Auth Proxy: https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/auth-proxy/
- authentik Proxy Provider nginx: https://docs.goauthentik.io/add-secure-apps/providers/proxy/server_nginx/
