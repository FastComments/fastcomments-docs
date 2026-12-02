まだ itslearning アプリライブラリに登録されていない LTI 1.3 ツールは、itslearning による登録が必要です。itslearning の開発者ドキュメントには、2つの方法が記載されています:

- アプリライブラリへの登録。相互の顧客からのリクエストがあった場合、itslearning がツールをグローバルなアプリライブラリに追加します。リクエストは、お近くの itslearning オフィスを通じて行います。
- サイト限定の登録。自分のサイト限定で独自のアプリを登録する機能は、お近くの itslearning サポートによって有効化できます。

itslearning のサポート担当者に連絡し、FastComments について上記のいずれかの方法をリクエストし、以下の値を提供してください。

#### FastComments ツールの設定

itslearning はツールプロバイダーに以下の値を要求します:

| itslearning のフィールド | FastComments の値 |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### プライバシーレベル

itslearning のツールのプライバシーレベルのデフォルトは Anonymous です。ユーザーの名前とメールアドレスを送信するプライバシーレベルをリクエストしてください。FastComments は名前をコメント投稿者の表示名として使用し、メールアドレスは通知に使用します。名前が送信されない場合、コメント投稿者は「LMS User」として表示されます。

#### デプロイメント ID

itslearning は顧客サイトごとにデプロイメント ID を生成するか、ツールに対して 1 つのグローバルなデプロイメント ID を使用できます。自分のサイト用のデプロイメント ID をリクエストしてください。

#### itslearning が返す値

登録後、itslearning は以下を提供します:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- デプロイメント ID

これらは次のステップのために保管してください。