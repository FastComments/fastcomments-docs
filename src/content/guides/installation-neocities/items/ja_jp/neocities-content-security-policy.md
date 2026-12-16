Neocitiesはすべてのページに `Content-Security-Policy` ヘッダーを送信します。このヘッダーは、ページが読み込んだり通信したりできる外部リソースを制限します。

2026年10月31日まで、無料アカウントのポリシーは、スクリプトが他のウェブサイトからデータをリクエストすること、およびフォームが他のウェブサイトに送信することをブロックしていました。これらのいずれかに依存するコメントウィジェットは、無料アカウントでは動作しませんでした。

この日付以降、無料アカウントでは緩和されたポリシーが使用されます:

[inline-code-attrs-start title = '無料アカウント向けNeocitiesのContent-Security-Policy'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastCommentsのコードは `cdn.fastcomments.com` から1つのスクリプトを読み込み、`fastcomments.com` から配信されるiframe内にコメントセクションをレンダリングします。このポリシーでは両方が許可されています。Supporterプランやサイトの変更は不要です。

コメントセクションが表示されない場合は、ページ上でブラウザの開発者コンソールを開き、`Content-Security-Policy` に言及するメッセージがないか確認してください。