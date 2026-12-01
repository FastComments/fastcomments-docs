`DomainConfig` オブジェクトは、テナントのドメインに対する設定を表します。

`DomainConfig` オブジェクトの構造は以下の通りです:

[inline-code-attrs-start title = 'ドメイン設定の構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** "fastcomments.com" や "www.example.com" のような URL ではなくドメイン。サブドメインに限定したい場合はサブドメインを含めても構いません。最大 1000 文字。 **/
    domain: string
    /** メール送信時に使用される From-Name。 **/
    emailFromName?: string
    /** メール送信時に使用される From-Email。この属性で指定したドメインから mail.fastcomments.com がメールを送信できるよう、SPF の設定を行ってください。 **/
    emailFromEmail?: string
    /** READONLY。オブジェクトが作成された日時。 **/
    createdAt: string
    /** このドメインに関連付けられたロゴ。メールで使用されます。HTTPS を使用してください。 **/
    logoSrc?: string
    /** このドメインに関連付けられた小さいサイズのロゴ。HTTPS を使用してください。 **/
    logoSrc100px?: string
    /** 送信されるすべてのメールのフッターで使用される配信解除 URL。https であり、設定済みドメインのいずれか、またはそのサブドメイン上にある必要があります。"[userId]" 変数をサポートします。SSO ユーザーはこの URL に直接リンクされます。その他のユーザーは、まず FastComments によって配信解除された後、この URL にリダイレクトされます。下記の「メールのカスタマイズについて」を参照してください。 **/
    footerUnsubscribeURL?: string
    /** 送信されるすべてのメールで使用されるヘッダー。例えば、配信率を改善するために配信解除関連のヘッダーを設定するのに便利です。List-Unsubscribe エントリーは "[userId]" 変数をサポートしますが、SSO ユーザーに対してのみ使用されます。 **/
    emailHeaders?: Record<string, string>
    /** すべての配信解除リンクを無効化します。推奨されず、配信率に悪影響を与える可能性があります。 **/
    disableUnsubscribeLinks?: boolean
    /** DKIM 設定。 **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM 設定の構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** DKIM レコード内のドメイン名。 **/
    domainName: string
    /** 使用する DKIM キーセレクター。 **/
    keySelector: string
    /** PEM 形式の公開鍵。GET レスポンスで返されます。 **/
    publicKey: string
    /** @deprecated API レスポンスでは返されなくなりました。後方互換性のため書き込み時には受け付けます。 **/
    privateKey?: string
}
[inline-code-end]

### 認証について

ドメイン設定は、あなたのアカウントでどのサイトが FastComments ウィジェットをホストできるかを判定するために使用されます。これは基本的な認証形式であり、ドメイン設定の追加や削除は、本番環境における FastComments インストールの可用性に影響を与える可能性があります。

そのドメインを無効にすることが意図されていない限り、現在使用中のドメインの `Domain Config` から `domain` プロパティを削除したり更新したりしないでください。

これは、[/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains) からドメインを削除するのと同じ動作です。

また、`My Domains` UI からドメインを削除すると、この UI から追加されたそのドメインに対応する設定も削除されることに注意してください。

### メールのカスタマイズについて

メールフッターの配信解除リンクや、多くのメールクライアントが提供するワンクリック配信解除機能は、この API を通じてそれぞれ `footerUnsubscribeURL` と `emailHeaders` を定義することで設定できます。

`footerUnsubscribeURL` は API を使わずに、[My Domains](https://fastcomments.com/auth/my-account/configure-domains) ページの **Show Advanced Options** にある各ドメインの **Unsubscribe Page** セクションで設定することもできます。

`footerUnsubscribeURL` は `https://` の URL であり、そのホストが設定済みドメインのいずれか、またはそのサブドメインである必要があります。例えば、`example.com` が設定されている場合、`https://example.com/unsubscribed` と `https://www.example.com/unsubscribed` の両方が許可されます。その他の URL はエラーコード `footer-unsubscribe-url-invalid` で拒否されます。

`footerUnsubscribeURL` の動作は、メールを受信するユーザーによって異なります:

- **SSO ユーザー**は、`[userId]` がそのユーザーの SSO ユーザー ID に置き換えられた状態で、あなたの URL に直接リンクされます。あなたのサイトが、例えば API を通じて `SSOUser` の `optedInNotifications` を `false` に設定するなどして、配信解除を行う責任を負います。
- **その他のすべてのユーザー**(ゲストコメント投稿者など)は、まず FastComments にリンクされます。これは、FastComments だけがそのユーザーのリクエストを検証できるためです。FastComments はすべてのコメント通知メールから配信解除した後、あなたの URL にリダイレクトするため、あなた自身のサイトで確認画面を表示できます。サインインは不要です。リンクの有効期限が切れている場合、FastComments はリダイレクトの代わりに独自のエラーページを表示します。

メールクライアントからのワンクリック配信解除は、すべてのユーザーに対して引き続き機能します。SSO ユーザー以外のユーザーには、`emailHeaders` で独自のヘッダーが定義されていても、常に FastComments の `List-Unsubscribe` および `List-Unsubscribe-Post` ヘッダーが付与されます。あなたのエンドポイントにはそのリクエストを検証する手段がないためです。メールクライアントはワンクリックリクエストをバックグラウンドで送信するため、それらがリダイレクトされることはありません。

### DKIM について

DKIM の DNS レコードを定義した後、定義された構造に従って DKIM 設定を含めて DomainConfig を更新するだけです。