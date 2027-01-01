Lovableアプリに訪問者がサインインする場合、Secure SSOを使用すると、アプリのアカウントでコメントできるようになります。このとき、`CommentWidget` 要素には、ユーザーに関する署名済みデータを含む `sso` プロパティも渡されます。形式については [Secure SSO ドキュメント](/guide-customizations-and-configuration.html#sso-secure) を参照してください。

署名は、[FastComments API secret](https://fastcomments.com/auth/my-account/api-secret) を使用して作成された HMAC-SHA256 ハッシュです。これはサーバーコードで作成する必要があります:

- TanStack Start を使用する新しい Lovable アプリでは、サーバーコードはアプリ内のサーバー関数として実行されます。
- 古い React および Vite アプリでは、サーバーコードはエッジ関数として実行されます。

API secret をコンポーネント内、ブラウザで実行されるその他のコード内、またはプロジェクトチャットのメッセージ内に記述しないでください。Lovable の `More` → `Secrets` で追加してください。`VITE_` で始まる変数には保存しないでください。Lovable はこれらの値をブラウザコードに含めるためです。

`FASTCOMMENTS_API_SECRET` という名前で secret を追加した後、プロジェクトチャットでこの機能を説明します:

[inline-code-attrs-start title = 'Secure SSO のプロンプト'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

公開する前に生成されたコードを確認してください。API secret はサーバーコードでのみ読み取られるべきであり、ユーザーはサーバー側のセッションから取得されるべきです。ブラウザから送信されたユーザー情報に署名する関数があると、訪問者が他のユーザーとしてコメントできてしまいます。