Document360には、ナレッジベースサイトが読み込める外部リソースを制限するオプションのコンテンツセキュリティポリシー(CSP)設定があります。有効になっている場合は、ポリシーにFastCommentsのドメインを追加してください。有効になっていない場合は、変更は不要です。

1. ナレッジベースポータルで、`Settings` > `Knowledge base site` > `Security` に移動します。
2. `Script source` フィールドに `https://cdn.fastcomments.com` を追加します。
3. `Frame source` フィールドに `https://fastcomments.com` を追加します。
4. `Save` をクリックします。

1つのフィールドに複数のドメインを指定する場合は、カンマで区切ってください。

EUリージョンのFastCommentsアカウントの場合は、代わりに `https://cdn-eu.fastcomments.com` と `https://eu.fastcomments.com` を使用してください。

ウィジェットが表示されない場合は、記事ページでブラウザの開発者コンソールを開き、`Content-Security-Policy` に言及しているメッセージがないか確認してください。