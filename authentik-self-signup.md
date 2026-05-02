# authentik でユーザー自己サインアップを有効にする手順

このドキュメントは、`auth.showway.biz` でユーザー自身がアカウントを作成し、authentik 経由のアプリを利用できるようにするための作業手順です。

## 1. 方針

authentik の自己サインアップは、`Enrollment` 用の Flow を作り、そこに複数の Stage を順番に bind して実現する。

基本構成:

```text
signup link
  -> Prompt stage
  -> ユーザー書き込みステージ
  -> Email verification stage
  -> User Login stage
  -> authentik session
```

聖明王院では、公開サインアップをいきなり全アプリへ許可しない。新規ユーザーは専用グループへ入れ、そのグループを許可した Application だけ利用できるようにする。

推奨初期設定:

- メール確認を必須にする
- 新規ユーザーを `myouou` グループへ追加する
- 各 Application はグループ単位で許可する
- 管理者向けアプリは `myouou-admins` など別グループで制限する
- 最初は自分の別メールアドレスでテストする

### 1.1 表記ルール

authentik の画面は日本語表示になっていることがあるため、この手順書では英語 UI と日本語 UI を併記する。

| 英語 UI | 日本語 UI の目安 |
| --- | --- |
| Applications | アプリケーション |
| Providers | プロバイダー |
| Outposts | アウトポスト |
| Customization | カスタマイズ |
| Directory | ディレクトリ |
| Users | ユーザー |
| Groups | グループ |
| Flows and Stages | フローとステージ |
| Flows | フロー |
| Stages | ステージ |
| Policies | ポリシー |
| Stage Bindings | ステージバインディング |
| Policy / Group / User Bindings | ポリシー / グループ / ユーザー バインディング |
| Create | 作成 |
| Edit | 編集 |
| Bind existing stage | 既存のステージをバインド |
| Bind existing policy/group/user | 既存のポリシー/グループ/ユーザーをバインド |
| Enrollment | 登録 |
| Authentication | 認証 |
| Prompt stage | プロンプトステージ |
| Email stage | メールステージ |
| User Write stage | ユーザー書き込みステージ |
| User Login stage | ユーザーログインステージ |
| Expression Policy | 式ポリシー |
| Identification stage | 識別ステージ |
| Application | アプリケーション |
| Policy binding | ポリシーバインディング |

日本語訳はバージョンや画面幅で多少変わることがある。迷ったら英語名、slug、stage 名で検索する。

## 2. 重要な注意点

自己サインアップを有効化すると、外部ユーザーが authentik ユーザーを作成できる。

既存の forward auth アプリで policy binding を設定していない場合、「authentik にログイン済みなら誰でも通す」状態になっている可能性がある。この状態で自己サインアップを公開すると、新規ユーザーが Redmine、Grafana、その他の前段保護アプリへ入れる可能性がある。

自己サインアップを公開する前に、Application ごとの許可グループを必ず確認する。

例:

- 管理系: `myouou-admins` のみ許可
- 一般利用アプリ: `myouou` を許可
- 個人用アプリ: 自分のユーザーまたは専用グループのみ許可

## 3. 事前確認

### 3.1 SMTP が動くことを確認する

メール確認を使うため、authentik からメール送信できる必要がある。

`/opt/authentik/.env` の例:

```env
AUTHENTIK_EMAIL__HOST=smtp.gmail.com
AUTHENTIK_EMAIL__PORT=587
AUTHENTIK_EMAIL__USERNAME=your-address@gmail.com
AUTHENTIK_EMAIL__PASSWORD=your-app-password
AUTHENTIK_EMAIL__USE_TLS=true
AUTHENTIK_EMAIL__USE_SSL=false
AUTHENTIK_EMAIL__TIMEOUT=30
AUTHENTIK_EMAIL__FROM=聖明王院 authentik <your-address@gmail.com>
```

変更した場合は authentik を再起動する。

```bash
cd /opt/authentik
docker compose up -d
docker compose logs --tail=100 worker server
```

authentik の管理画面で、メール送信テストができる場合は先に実施する。

### 3.2 既存 Application の許可条件を確認する

`アプリケーション -> アプリケーション`

ここで各 Application を開き、policy binding を確認する。

自己サインアップユーザーに使わせたくない Application は、`myouou-admins` など管理者グループで制限する。

確認する対象:

- `redmine`
- `grafana`
- `wallpapermaker`
- その他の forward auth Application
- OIDC Application

## 4. グループを作る

`ディレクトリ -> グループ -> 作成`

作成するグループ:

```text
myouou
```

用途:

- 自己サインアップで作成されたユーザーを入れる
- 一般ユーザーに開放してよい Application の policy binding に使う

必要なら、管理者用に以下も用意する。

```text
myouou-admins
```

`myouou` は一般利用者用、`myouou-admins` は管理者用として使う。
画面上の説明や表示名を入れられる場合は、`聖明王院`、`聖明王院 管理者` のように日本語で補足してよい。

## 5. Enrollment Flow を作る

`フローとステージ -> フロー -> 作成`

設定:

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 入力 | Name / 名前 | `聖明王院アカウント登録フロー` |
| 入力 | Title / タイトル | `聖明王院アカウント登録` |
| 入力 | Slug / スラッグ | `myouou-enrollment` |
| 選択 | Designation / 指定 | `Enrollment` |
| 選択 | Authentication / 認証 | `none` |
| 選択 | Layout / レイアウト | `stacked` |

作成直後の Flow は空なので、まだ登録処理は動かない。
次の章以降で作成する各 Stage を、この Flow の `Stage Bindings` / `ステージバインディング`
タブから順番に追加する。

最終的な Stage Binding の順序は以下にする。作成順ではなく、この `Order` が実行順になる。

| Order / 順序 | Stage / ステージ |
| --- | --- |
| `10` | `聖明王院 登録フォーム` |
| `20` | `聖明王院 登録ユーザー作成` |
| `30` | `聖明王院 メール確認` |
| `40` | `聖明王院 登録後ログイン` |

## 6. Prompt stage を作る

`フローとステージ -> ステージ -> 作成`

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Type / 種類 | `Prompt stage` |
| 入力 | Name / 名前 | `聖明王院 登録フォーム` |

この stage には、ユーザー登録で入力させる prompt を追加する。

### 6.1 ハマりどころ: Prompt の選択 UI はたいへん奥ゆかしい

既存 prompt を選択する画面では、同じ `Username` や `Password` に見える項目が複数ある。
この UI はたいへん奥ゆかしく、どの prompt がどの用途なのかを積極的には主張しない。
そのため、表示名だけで選ばず、必ずオブジェクト名まで確認する。

既存 prompt は流用せず、今回の登録フォーム専用 prompt を作る。
既存 prompt にはユーザー設定用やパスワード変更用の式が入っているものがあり、匿名ユーザーで実行すると
`AnonymousUser object has no attribute group_attributes` のようなエラーになることがある。

`フローとステージ -> プロンプト -> 作成` で以下 4 つを作る。

| 操作 | Name / 名前 | Field key / フィールドキー | Type / 種類 | Label / ラベル | Required / 必須 |
| --- | --- | --- | --- | --- | --- |
| 入力/選択 | `聖明王院 登録 ユーザー名` | `username` | `Username` | `ユーザー名` | yes |
| 入力/選択 | `聖明王院 登録 名前` | `name` | `Text` | `名前` | yes |
| 入力/選択 | `聖明王院 登録 メールアドレス` | `email` | `Email` | `メールアドレス` | yes |
| 入力/選択 | `聖明王院 登録 パスワード` | `password` | `Password` | `パスワード` | yes |

Prompt stage の `選択されたフィールド` には、この 4 つだけを入れる。

Prompt stage の `検証ポリシー` / `選択されたポリシー` は空にする。
既存 stage や既存 prompt から紛れ込んだ default policy は、匿名ユーザーの登録フォームでは使わない。

特に以下は外す。

| 外すポリシー | 理由 |
| --- | --- |
| `default-user-settings-authorization` | ユーザー設定画面用。匿名ユーザーでは `group_attributes` エラーになる |
| `default-oobe-prefill-user` | 初期セットアップ用。Enrollment flow では `flow_plan` エラーになる |

これらが入っていると、登録フォーム送信時に以下のようなエラーになる。

```text
'AnonymousUser' object has no attribute 'group_attributes'
'flow_plan'
```

次のような既存 prompt は選ばない。

| 選ばない項目 | 理由 |
| --- | --- |
| `default-user-settings-field-username` | ユーザー設定用。匿名登録フォームでは使わない |
| `default-user-settings-field-name` | ユーザー設定用。匿名登録フォームでは使わない |
| `default-user-settings-field-email` | ユーザー設定用。匿名登録フォームでは使わない |
| `default-password-change-field-password` | パスワード変更用。登録フォームでは使わない |
| `initial-setup-field-password-repeat` | パスワード確認欄が追加される。今回は使わない |
| `default-password-change-field-password-repeat` | パスワード確認欄が追加される。今回は使わない |

最終的な登録画面は、`Username`, `Name`, `Email`, `Password` の 4 項目だけになる。

`username` は authentik のログイン名になる。既存ユーザーと重複できない。

OIDC 連携するアプリでは、後から既存ユーザー照合に `email` を使うことが多い。Redmine や Memos のように email matching を使うアプリでは、ここで入力する email が重要になる。

作成後、この Stage を `聖明王院アカウント登録フロー` に追加する。
Flow の `Stage Bindings` / `ステージバインディング` タブを開き、既存 Stage として追加する。

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Stage / ステージ | `聖明王院 登録フォーム` |
| 入力 | Order / 順序 | `10` |

## 7. Email verification stage を作る

`フローとステージ -> ステージ -> 作成`

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Type / 種類 | `Email stage` |
| 入力 | Name / 名前 | `聖明王院 メール確認` |

設定:

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 入力 | Subject / 件名 | `聖明王院アカウントのメールアドレス確認` |
| 選択 | Template / テンプレート | `Account Confirmation` |
| 入力 | Token expiry / トークン有効期限 | 例 `minutes=30` |

この stage は、ユーザー書き込みステージで作成された pending user の email に確認メールを送る。
メール確認が終わらない限り、後続の User Login stage へ進ませない。

作成後、この Stage を `聖明王院アカウント登録フロー` に追加する。
Flow の `Stage Bindings` / `ステージバインディング` タブを開き、既存 Stage として追加する。

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Stage / ステージ | `聖明王院 メール確認` |
| 入力 | Order / 順序 | `30` |

Email stage には送信先設定用 policy を追加しない。
User Write stage の後に置けば、Email stage は pending user の email 宛に送信できる。
`flow_plan` を触る Expression Policy は評価タイミングが分かりづらく、`Request denied` や `flow_plan` エラーの原因になりやすいため、この手順では使わない。

メール送信に失敗する場合は、authentik worker のログを確認する。

```bash
cd /opt/authentik
docker compose logs --tail=200 worker
```

## 8. ユーザー書き込みステージを作る

`フローとステージ -> ステージ -> 作成`

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Type / 種類 | `ユーザー書き込みステージ` |
| 入力 | Name / 名前 | `聖明王院 登録ユーザー作成` |

設定:

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | User creation mode / ユーザー作成モード | `Create when required` または `Always create` |
| ON/OFF | Create users as inactive / ユーザーを非アクティブとして作成 | disabled |
| 選択 | Create users group / 作成ユーザーのグループ | `myouou` |
| 選択 | User type / ユーザー種別 | `Internal` |
| 入力 | User path template / ユーザーパステンプレート | `users` |

`User path template` / `ユーザーパステンプレート` はグループ所属ではない。
authentik 内部でユーザーを分類するためのパスなので、小規模運用では初期値の `users` のままでよい。
新規ユーザーを `myouou` グループに入れる設定は、別項目の `Create users group` / `作成ユーザーのグループ` で行う。

`Create users as inactive` を enabled にすると、登録直後のユーザーはログインできない。管理者承認制にしたい場合は enabled にする。

今回の「ユーザー自身でサインアップして利用できるようにする」用途では、まず disabled にする。ただし、Application 側のグループ制限を必ず先に整える。

作成後、この Stage を `聖明王院アカウント登録フロー` に追加する。
Flow の `Stage Bindings` / `ステージバインディング` タブを開き、既存 Stage として追加する。

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Stage / ステージ | `聖明王院 登録ユーザー作成` |
| 入力 | Order / 順序 | `20` |

## 9. User Login stage を作る

`フローとステージ -> ステージ -> 作成`

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Type / 種類 | `User Login stage` |
| 入力 | Name / 名前 | `聖明王院 登録後ログイン` |

設定:

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 入力 | Session duration / セッション期間 | 例 `hours=8` |
| ON/OFF | Terminate other sessions / 他のセッションを終了 | 必要なら enabled |

この stage は、ユーザー書き込みステージで作成された pending user を現在のブラウザセッションへログインさせる。

作成後、この Stage を `聖明王院アカウント登録フロー` に追加する。
Flow の `Stage Bindings` / `ステージバインディング` タブを開き、既存 Stage として追加する。

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Stage / ステージ | `聖明王院 登録後ログイン` |
| 入力 | Order / 順序 | `40` |

## 10. ログイン画面にサインアップリンクを出す

ログイン画面にサインアップリンクを出すには、Authentication flow の Identification stage に Enrollment flow を設定する。
英語 UI では `Need an account?` の後に、Enrollment flow の Title が表示される。
今回の Title なら、`Need an account? 聖明王院アカウント登録` のように表示される。

通常は以下を編集する。

`フローとステージ -> ステージ -> default-authentication-identification`

設定:

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | Enrollment flow / 登録フロー | `聖明王院アカウント登録フロー` |

もし Application や Brand が独自の Authentication flow を使っている場合は、その flow 内の Identification stage を編集する。

保存後、未ログイン状態で `https://auth.showway.biz/` またはアプリのログイン開始画面を開き、サインアップリンクが表示されることを確認する。

## 11. Application 側の許可グループを設定する

自己サインアップユーザーに使わせたい Application にだけ、`myouou` を許可する。

例:

`アプリケーション -> アプリケーション -> grafana -> ポリシー / グループ / ユーザー バインディング`

| 操作 | 項目 | 値 |
| --- | --- | --- |
| 選択 | 追加する種類 | `既存のグループをバインド` |
| 選択 | Group / グループ | `myouou` |

管理者だけにしたい Application は、`myouou` を追加しない。代わりに `myouou-admins` を追加する。

Application に policy binding が無い場合の挙動は設定や Provider によって危険側になり得るため、
自己サインアップ公開前に全 Application へ許可条件を明示的に設定する。

## 12. 動作確認

### 12.1 新規登録

シークレットウィンドウで確認する。

1. `https://auth.showway.biz/` を開く
2. `Need an account? 聖明王院アカウント登録` または日本語 UI の登録リンクを押す
3. `username`, `name`, `email`, `password` を入力する
4. 確認メールを受け取る
5. メール内のリンクを開く
6. authentik にログイン済みになる

### 12.2 ユーザー作成結果

管理者で確認する。

`ディレクトリ -> ユーザー`

確認ポイント:

- 新規ユーザーが作成されている
- Active になっている
- Email が正しい
- `myouou` グループに入っている
- Superuser になっていない

メール配送の都合などでメール確認を手動で迂回した場合は、`myouou` グループ所属が自動反映されているか必ず確認する。
入っていなければ、`ディレクトリ -> ユーザー -> 対象ユーザー` から手動で `myouou` グループへ追加する。

### 12.3 アプリへのアクセス

自己サインアップユーザーで確認する。

- 許可した Application に入れる
- 許可していない Application には入れない
- 管理者画面に入れない

## 13. 管理者承認制にしたい場合

誰でも即利用できる状態を避けたい場合は、ユーザー書き込みステージを以下に変更する。

- Create users as inactive: enabled

この場合の流れ:

1. ユーザーがサインアップする
2. メール確認後、inactive user として作成される
3. 管理者が `ディレクトリ -> ユーザー` で内容を確認する
4. 問題なければ Active にする
5. 必要なグループへ追加する

承認制にする場合は、User Login stage で即ログインさせるより、登録完了メッセージを表示して管理者承認待ちにする構成も検討する。

## 14. ドメイン制限を入れたい場合

登録できるメールアドレスを特定ドメインだけにしたい場合は、Email verification stage またはユーザー書き込みステージの前に Expression Policy を追加する。

例: `@example.com` だけ許可する。

```python
email = request.context.get("prompt_data", {}).get("email", "")
return email.endswith("@example.com")
```

聖明王院のように家族・関係者向けで使う場合は、完全公開よりも以下のどちらかが安全。

- 招待制にする
- 許可メールドメインを制限する

## 15. CAPTCHA を入れたい場合

公開インターネットから誰でもサインアップできるようにする場合は、bot 対策として CAPTCHA stage を追加する。

追加位置:

```text
Prompt stage
  -> CAPTCHA stage
  -> ユーザー書き込みステージ
  -> Email verification stage
  -> User Login stage
```

Identification stage に CAPTCHA を組み込む場合、公式 docs では Invisible mode が必要とされている。Enrollment flow の単独 stage として入れる場合も、実際の画面表示と失敗時の挙動をテストしてから公開する。

## 16. 切り戻し

サインアップを止めるだけなら、Authentication flow の Identification stage から Enrollment flow の設定を外す。

手順:

1. `フローとステージ -> ステージ -> default-authentication-identification` を開く
2. Enrollment flow を empty にする
3. 保存する
4. 未ログイン画面からサインアップリンクが消えたことを確認する

必要なら追加で以下を行う。

- `聖明王院アカウント登録フロー` を無効化または削除する
- 自己サインアップで作成されたユーザーを inactive にする
- `myouou` の Application binding を外す

## 17. 作業ログ

実施しながらここを更新する。

- [ ] SMTP 設定を確認した
- [ ] 既存 Application の policy binding を確認した
- [ ] `myouou` グループを作成した
- [ ] `聖明王院アカウント登録フロー` を作成した
- [ ] Prompt stage を作成して Flow に追加した
- [ ] ユーザー書き込みステージを作成して Flow に追加した
- [ ] Email verification stage を作成して Flow に追加した
- [ ] User Login stage を作成して Flow に追加した
- [ ] ログイン画面に Enrollment flow を設定した
- [ ] テストユーザーでサインアップした
- [ ] テストユーザーのグループと権限を確認した
- [ ] 許可アプリと拒否アプリのアクセス確認をした

## 18. 参考

- authentik Flows: https://docs.goauthentik.io/add-secure-apps/flows-stages/flow/
- authentik Prompt stage: https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/prompt/
- authentik Email stage: https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/email/
- authentik User Write stage: https://docs.goauthentik.io/docs/add-secure-apps/flows-stages/stages/user_write
- authentik User Login stage: https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/user_login/
- authentik Identification stage: https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/identification/
