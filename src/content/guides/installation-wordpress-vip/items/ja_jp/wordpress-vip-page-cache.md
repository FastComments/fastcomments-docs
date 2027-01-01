WordPress VIPのページキャッシュは、デフォルトで `200` レスポンスを30分間保存します([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/))。FastCommentsウィジェットは訪問者のブラウザ上でレンダリングされます。キャッシュされたHTMLには `<div id="fastcomments-widget">` 要素と、`cdn.fastcomments.com`(EUアカウントの場合は `cdn-eu.fastcomments.com`)から読み込まれるスクリプトが含まれています。WordPressにログインしていない訪問者の場合、ページ内のウィジェット設定は投稿を識別する情報のみを含むため、同じキャッシュされたページを全員に配信できます。新しいコメントはキャッシュをパージせずに表示されます。

#### ログインユーザーとSSO

プラグインのSSOオプションが有効になっている場合、各ページにはログイン中のWordPressユーザー向けのSSOペイロードが含まれます。ログイン済みのWordPressユーザーによるリクエストはページキャッシュをバイパスするため、あるユーザーのSSOペイロードを含むページが別の訪問者に配信されることはありません。

同じルールがプラグインの設定ページとそのREST APIリクエストにも適用されます。これらは管理者のログインCookieとともに送信されます。

#### セットアップ後のキャッシュパージ

FastCommentsのセットアップが完了する前にキャッシュされたページは、キャッシュエントリが期限切れになるまで、テーマの以前のコメントセクションを表示し続けます。特定のページをすぐに更新するには、[ページキャッシュパージツール](https://docs.wpvip.com/how-tos/flush-the-page-cache/)を使用してください:

- WordPress管理ツールバー:ログインした状態で投稿を開き、`Purge Page Cache` をクリックします。
- WordPress管理画面:`VIP > Purge Cache` に移動し、`Purge a specific URL` を選択して完全なURLを入力します。
- VIP Dashboard:環境を選択し、`Performance > Cache` に移動して、最大4,000件のURLを1行に1件ずつ入力し、`Purge` を選択します。
- VIP-CLI:URLを `cache purge-url` に渡します:

[inline-code-attrs-start title = 'VIP-CLIで投稿をパージする'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` にはサイト全体のキャッシュをパージするオプションもあります。WordPress VIPは、完全なパージが一時的な不安定さやパフォーマンスの問題を引き起こす可能性があると警告しています。これを行わなくても、キャッシュされたページは30分以内に更新されます。