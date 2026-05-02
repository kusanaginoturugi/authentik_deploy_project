# authentik Forward Auth for Rails Apps

このドキュメントは、`wallpapermaker.showway.biz` で実施した `authentik` の forward auth 導入手順を、他の Rails アプリにも展開できるように整理したメモです。

対象:

- ホスト側 `nginx` が公開入口
- Rails アプリは別 upstream に `proxy_pass`
- まずは `BASIC 認証` の置き換えとして `authentik` を前段に入れたい

非対象:

- Rails アプリ自身のログイン機構を `authentik OIDC/SAML` に置き換える作業
- アプリ内の認可ロジックまで `authentik` に寄せる作業

## 1. どういう方式か

今回は `authentik` の `Proxy Provider` を `フォワード認証（単一アプリ）` で使い、ホスト側 `nginx` の `auth_request` で Rails アプリの前段認証を行う。

構成:

```text
browser
  -> host nginx
  -> authentik forward auth
  -> rails upstream
```

## 2. 向いているケース

- 今まで `BASIC 認証` だけで守っていた
- まずはアプリを無改造で保護したい
- ユーザー管理を `authentik` 側へ寄せたい

## 3. 向いていないケース

- Rails アプリ自体にログイン機構がある
- アプリ内ユーザーと `authentik` ユーザーを統合したい
- ログイン後のユーザー識別をアプリ側でも厳密に使いたい

この場合は選択肢が 2 つある。

- 前段に `authentik` を追加して二重ログインにする
- 将来的に Rails アプリへ `OIDC` を実装して、アプリ内ログインを `authentik` に寄せる

最初の導入としては、`BASIC 認証` の置き換え用途だけに forward auth を使うのが安全。

## 4. authentik 側の設定

### 4.1 Provider を作る

`Applications -> Providers -> Create`

- タイプ: `Proxy Provider`
- 方式: `フォワード認証（単一アプリ）`
- プロバイダー名:
  - 例: `wallpapermaker-forward-auth`
- 認可フロー:
  - `default-provider-authorization-implicit-consent`
- 外部ホスト:
  - 例: `https://wallpapermaker.showway.biz`
- トークン有効期限:
  - 例: `hours=24`

### 4.2 Application を作る

`Applications -> Applications -> Create`

- 名前:
  - 例: `wallpapermaker`
- Provider:
  - さっき作成した `wallpapermaker-forward-auth`

### 4.3 Embedded Outpost に追加する

`Applications -> Outposts -> authentik Embedded Outpost -> Edit`

- `利用可能なアプリ` にある `wallpapermaker` を
- `選択されたアプリ` に移す

ここが抜けると、`/outpost.goauthentik.io/auth/nginx` が `404` になる。

## 5. nginx 側の設定

## 5.1 例: Rails アプリ向け vhost

```nginx
upstream wallpapermaker_app {
    server 192.168.3.248:3006;
}

server {
    server_name wallpapermaker.showway.biz;

    root /home/ubuntu/wallpapermaker/public;

    try_files $uri $uri/index.html @wallpapermaker_app;

    # 静的アセットは認証開始に巻き込まない
    location ^~ /assets/ {
        proxy_pass http://wallpapermaker_app;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Ssl on;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    }

    location = /favicon.ico {
        proxy_pass http://wallpapermaker_app;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Ssl on;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    }

    location @wallpapermaker_app {
        auth_request /outpost.goauthentik.io/auth/nginx;
        error_page 401 = @goauthentik_proxy_signin;

        auth_request_set $auth_cookie $upstream_http_set_cookie;
        add_header Set-Cookie $auth_cookie;

        auth_request_set $authentik_username $upstream_http_x_authentik_username;
        auth_request_set $authentik_groups $upstream_http_x_authentik_groups;
        auth_request_set $authentik_email $upstream_http_x_authentik_email;
        auth_request_set $authentik_name $upstream_http_x_authentik_name;
        auth_request_set $authentik_uid $upstream_http_x_authentik_uid;

        proxy_pass http://wallpapermaker_app;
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

    access_log /var/log/nginx/wallpapermaker/access.log;
    error_log  /var/log/nginx/wallpapermaker/error.log;

    listen 443 ssl http2;
    ssl_certificate /etc/letsencrypt/live/wallpapermaker.showway.biz/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/wallpapermaker.showway.biz/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
    if ($host = wallpapermaker.showway.biz) {
        return 301 https://$host$request_uri;
    }

    server_name wallpapermaker.showway.biz;
    listen 80;
    return 404;
}
```

## 5.2 ポイント

- `auth_request` は upstream に入る直前で実施する
- `/outpost.goauthentik.io` は `authentik` に流す
- `/assets/` や `/favicon.ico` は forward auth の開始対象にしない
- `Host` は `proxy_set_header Host $host;` のまま渡す
- `BASIC 認証` は削除する

## 6. 反映手順

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 7. 確認手順

### 7.1 Outpost 疎通

```bash
curl -vk https://wallpapermaker.showway.biz/outpost.goauthentik.io/ping
```

期待値:

- `204`

### 7.2 auth endpoint 確認

```bash
curl -vk https://wallpapermaker.showway.biz/outpost.goauthentik.io/auth/nginx
```

期待値:

- `404` ではない
- 未認証なら `401`
- 認証済み cookie があれば `200`

### 7.3 ブラウザ確認

期待する流れ:

1. `GET /` が `302`
2. `/outpost.goauthentik.io/start` に飛ぶ
3. `authentik` でログイン
4. `/outpost.goauthentik.io/callback` から元 URL に戻る
5. `/` が `200`

## 8. 今回ハマった点

### 8.1 Embedded Outpost に app を入れていなかった

症状:

- `/outpost.goauthentik.io/auth/nginx` が `404`
- nginx error log に:

```text
auth request unexpected status: 404
```

原因:

- `Application` を作っただけで、`Embedded Outpost` に割り当てていなかった

### 8.2 静的アセットまで認証開始していた

症状:

- `/assets/...css` まで `/outpost.goauthentik.io/start?...` に飛ぶ
- callback が `400`

原因:

- CSS/JS/画像も `auth_request` の対象にしていた

対処:

- `/assets/`
- `/favicon.ico`

などは直接 upstream に流す

### 8.3 `curl /auth/nginx` は状況によって `200` になる

これは `authentik` の session cookie が既にあると正常に起こる。
そのため、`404` かどうかの判定が最優先。

## 9. 他の Rails アプリへ展開する時の見方

最小変更で済むのは、次のようなアプリ。

- 既に `nginx -> rails upstream` で配信している
- 入口に `BASIC 認証` を置いていただけ
- アプリ自体のログインと連携する必要がまだない

展開時に置き換えるもの:

- `server_name`
- `upstream` 名
- upstream の IP / port
- `root`
- `log` パス

## 10. 既存ログインがあるアプリについて

これは今回の `wallpapermaker` より一段難しい。

### パターン A: 前段認証だけ追加する

- `authentik` でまずログイン
- その後、アプリ自身のログインも必要
- 二重ログインになる

向いているケース:

- まずはアクセス制限だけしたい
- アプリ改修は後回し

### パターン B: アプリ自身を `OIDC` 対応させる

- アプリのログイン機構を `authentik` と統合する
- 実装工数は増える
- ユーザー体験は自然

向いているケース:

- ちゃんと SSO したい
- アプリ側のユーザー情報と連携したい

## 11. 実務上のおすすめ

- まずは `BASIC 認証` の置き換え対象から forward auth を展開する
- 既存ログインがあるアプリは、いったん後回しにする
- その後、必要性が高いものから `OIDC` 対応を検討する
