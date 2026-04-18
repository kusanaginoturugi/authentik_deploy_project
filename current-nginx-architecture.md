# Current Nginx Architecture

このドキュメントは、現在の `showway.biz` 系サーバ構成を整理したメモです。
特に、`nginx` をホストへ移し、PHP アプリのために `nginx` をコンテナ内にも残した構成を説明します。

## 1. 全体構成

```text
[ Internet ]
     |
     | 80 / 443
     v
+--------------------------------------------------+
| EC2 host                                         |
| Ubuntu 24.04                                     |
|                                                  |
|  nginx (host)                                    |
|  - 公開入口                                      |
|  - TLS 終端                                      |
|  - Basic 認証                                    |
|  - vhost ごとの振り分け                          |
|  - 各アプリへの reverse proxy                    |
|                                                  |
|  +--------------------------------------------+  |
|  | Docker on host                             |  |
|  |                                            |  |
|  |  memos                                     |  |
|  |   - localhost 側ポートで待受               |  |
|  |                                            |  |
|  |  (将来) authentik                          |  |
|  +--------------------------------------------+  |
|                                                  |
|  +--------------------------------------------+  |
|  | systemd-nspawn container: showway          |  |
|  | IP: 192.168.64.8                           |  |
|  |                                            |  |
|  |  nginx (container)                         |  |
|  |   - PHP アプリ用 Web サーバ                |  |
|  |   - /srv/http/* を配信                     |  |
|  |   - php-fpm へ転送                         |  |
|  |                                            |  |
|  |  php-fpm                                   |  |
|  |                                            |  |
|  |  PHP applications                          |  |
|  |   - WordPress (mf.showway.biz)             |  |
|  |   - InvoicePlane                           |  |
|  |   - その他 PHP アプリ                      |  |
|  |                                            |  |
|  |  Non-PHP applications                      |  |
|  |   - 3000, 3001, 3002 ... で待受            |  |
|  +--------------------------------------------+  |
+--------------------------------------------------+
```

## 2. 役割分担

### ホスト側 `nginx`

- インターネットからの `80/443` の受け口
- TLS 終端
- Basic 認証
- `server_name` ごとの振り分け
- コンテナ IP やローカル Docker アプリへの reverse proxy

### コンテナ側 `nginx`

- PHP アプリ用の Web サーバ
- `root /srv/http/...` での静的ファイル配信
- `php-fpm` への `fastcgi_pass`
- WordPress や InvoicePlane のアプリ固有 rewrite 処理

### `php-fpm`

- PHP 実行系
- コンテナ内 `nginx` からのみ利用

### ホスト上の Docker

- `memos` のような単体アプリを配置
- 将来的には `authentik` もここに置く想定

## 3. 通信パターン

### 3.1 Non-PHP アプリ

```text
browser
  -> host nginx
  -> 192.168.64.8:3006
  -> app
```

例:

- `wallpapermaker.showway.biz`
- `itementry.showway.biz`
- `summa.showway.biz`

### 3.2 PHP アプリ

```text
browser
  -> host nginx
  -> 192.168.64.8:80
  -> container nginx
  -> php-fpm
  -> PHP application
```

例:

- `mf.showway.biz`
- `invoiceplane.showway.biz`

### 3.3 ホスト Docker アプリ

```text
browser
  -> host nginx
  -> 127.0.0.1:5230
  -> memos container
```

## 4. 代表例

### 4.1 `mf.showway.biz`

```text
host nginx
  - TLS 終端
  - Basic 認証
  - proxy_pass -> 192.168.64.8:80

container nginx
  - root /srv/http/mf
  - WordPress 用 rewrite
  - php-fpm へ転送
```

### 4.2 `invoiceplane.showway.biz`

```text
host nginx
  - TLS 終端
  - Basic 認証
  - proxy_pass -> 192.168.64.8:80

container nginx
  - root /srv/http/ip
  - front controller へ集約
  - php-fpm へ転送
```

### 4.3 `memos.showway.biz`

```text
host nginx
  - TLS 終端
  - proxy_pass -> 127.0.0.1:5230

host Docker
  - memos
```

## 5. 設計上のポイント

- 公開ポートは原則 `80/443` のみ
- `systemd-nspawn` の `Port=` は使わず、コンテナ IP へ直接接続
- 入口はホスト側 `nginx` に一本化
- PHP アプリだけはコンテナ内 `nginx` を残して二段構成
- Non-PHP アプリは `host nginx -> app port` の一段構成

## 6. メリット

- TLS と認証をホスト側で一元管理できる
- 公開入口が一本化される
- PHP アプリのファイルをコンテナ内に閉じ込められる
- 将来 `authentik` をホスト側 `nginx` 配下に差し込みやすい

## 7. デメリット

- PHP アプリだけ `nginx` が二段になる
- ログ確認箇所がホスト側とコンテナ側に分かれる
- `Host` や `X-Forwarded-*` の整合が必要

## 8. 補足

- WordPress 系は reverse proxy 配下で HTTPS を正しく認識させる追加調整が必要
- InvoicePlane は WordPress 用設定ではなく、専用の PHP ハンドラ設定が必要
- `memos` のような単体アプリはホスト側 `nginx` から直接プロキシするだけでよい
