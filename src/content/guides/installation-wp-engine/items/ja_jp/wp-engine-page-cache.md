WP Engineはデフォルトで600秒(10分)間ページをキャッシュします([Manage Server and Browser Caching](https://wpengine.com/support/cache/))。FastCommentsウィジェットは訪問者のブラウザ上でレンダリングされます。キャッシュされたHTMLには `<div id="fastcomments-widget">` 要素と、`cdn.fastcomments.com`(EUアカウントの場合は `cdn-eu.fastcomments.com`)から読み込まれるスクリプトが含まれています。WordPressにログインしていない訪問者の場合、ページ内のウィジェット設定は投稿を識別するだけなので、同じキャッシュ済みページを全員に提供できます。新しいコメントはキャッシュをクリアしなくても表示されます。

#### 有効化後のキャッシュクリア

プラグインを有効化する前にキャッシュされたページは、キャッシュエントリが期限切れになるまで、テーマの以前のコメントセクションを含んだままです。すぐに更新するには、FastCommentsのセットアップ完了後に一度キャッシュをクリアしてください。[Manage Server and Browser Caching](https://wpengine.com/support/cache/) に記載の以下のいずれかの方法を使用します:

- WordPress管理画面: メインメニューの `WP Engine` タブをクリックし、`Caching` を選択して、`Clear All Caches` をクリックします。
- User Portal: `Sites` ページで環境名をクリックし、左メニュー(`Manage` の下)の `Cache` を選択して、`Clear all caches` を選択します。

`Clear All Caches` は、有効になっている場合、Edge Full Page Cacheもパージします。

#### ログインユーザーとSSO

プラグインのSSOオプションが有効な場合、各ページにはログイン中のWordPressユーザー向けのSSOペイロードが含まれます。WP Engineのデフォルトのキャッシュ除外設定には、名前に `wordpress_` を含み、値が設定されているCookieを伴うすべてのリクエストが含まれており、これには `wordpress_logged_in_` Cookieも含まれます。また、WP Engineは[ログインユーザーのセッションはページキャッシュをバイパスする](https://wpengine.com/support/cookies-and-php-sessions/)と明記しています。したがって、あるユーザーのSSOペイロードを含むページが、別の訪問者に提供されることはありません。

同じ除外は、セットアップページから送信されるプラグインのREST APIリクエストにも適用されます。これらは管理者のログインCookieと共に送信されます。

#### Edge Full Page CacheとCDN

Edge Full Page Cache(EFPC)は、Global Edge SecurityまたはAdvanced Network上のドメインについて、WP Engineのネットワーク上にページHTMLをキャッシュします。WP Engineのドキュメントには、EFPCはカスタムCookieの除外を尊重せず、メンバーシッププラグインやLMSプラグインのページのようにPHPでパーソナライズされたコンテンツを生成するページは、EFPCでは正しく動作しない可能性があると記載されています。ドメインでEFPCが有効で、FastComments SSOがオンになっている場合は、ログイン済みページが共有されていないことを確認してください。WordPressにログインして投稿を開き、同じ投稿をプライベートブラウザウィンドウで開いてください。プライベートウィンドウのウィジェットには、ログイン状態として表示されていてはなりません。

WP Engine CDNはサイトの静的アセットを配信します。FastCommentsスクリプトとウィジェットのAPIリクエストはサイトのドメインではなくFastCommentsのサーバーに送信されるため、WP Engine CDNはこれらをキャッシュしません。