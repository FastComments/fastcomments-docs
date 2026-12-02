PressCACHEは、PagelyのNGINXベースのページキャッシュです。FastCommentsウィジェットは訪問者のブラウザ上でレンダリングされます。キャッシュされたHTMLには `<div id="fastcomments-widget">` 要素と、`cdn.fastcomments.com`(EUアカウントの場合は `cdn-eu.fastcomments.com`)から読み込まれるスクリプトが含まれています。WordPressにログインしていない訪問者に対しては、ページ内のウィジェット設定が投稿を識別するだけで済むため、同じキャッシュされたページを全員に配信できます。新しいコメントはキャッシュをパージしなくても表示されます。

#### 有効化後のキャッシュのパージ

プラグインが有効化される前にキャッシュされたページには、テーマの以前のコメントセクションがまだ含まれています。PressCACHEは投稿が変更または公開された際に[関連ページを自動的にパージ](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)しますが、プラグインの有効化はどの投稿も変更しません。FastCommentsのセットアップが完了したら、Pagelyの[パージ手順](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site)にあるいずれかの方法を使用して、キャッシュされたすべてのページを一度パージしてください:

- WordPress管理画面:`Pagely` をクリックし、`App Dashboard` をクリックして、`Purge All Caches + CDN` を押します。
- Atomicコントロールパネル:左メニューの `Apps` をクリックし、アプリを選択して、アプリ名の下にあるCDNアイコンをクリックし、`Purge Cache` をクリックします。`Last Purged` の日付が現在時刻に更新されます。
- SSH経由のWP-CLIで、サイトのホームディレクトリから実行する([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'PagelyのページキャッシュとCDNのパージ'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### ログインユーザーとSSO

プラグインのSSOオプションが有効になっている場合、各ページにはログイン中のWordPressユーザー向けのSSOペイロードが含まれます。PressCACHEは、WordPressにログインしている訪問者にはキャッシュされたページを配信しません([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work))。そのため、あるユーザーのSSOペイロードを含むページが、別の訪問者に配信されることはありません。

Pagelyは[カスタムキャッシュキー](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules)を設定できます。これには、ログインユーザーにキャッシュされたページを配信するキーも含まれます。FastComments SSOが有効な間は、ログインユーザー向けにページをキャッシュするルールを使用しないでください。

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN)は、CSS、JavaScript、画像、フォントなどのサイトの静的アセットを配信します。FastCommentsのスクリプトとウィジェットのAPIリクエストは、サイトのドメインではなくFastCommentsのサーバーに送られるため、PressCDNはそれらをキャッシュしません。