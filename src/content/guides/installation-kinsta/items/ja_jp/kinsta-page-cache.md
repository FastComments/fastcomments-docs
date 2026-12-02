Kinstaはサーバーレベルでページ全体をキャッシュし、Edge Cachingが有効な場合はCloudflareのネットワーク上でもキャッシュします。FastCommentsは、除外設定やキャッシュルールなしで、これら両方のキャッシュと連携します。

#### 匿名ビジター

プラグインは `<div id="fastcomments-widget">` 要素と、`cdn.fastcomments.com` から読み込まれ `FastCommentsUI` を呼び出すスクリプトを出力します。コメントはビジターのブラウザー内で読み込まれ、HTMLにはレンダリングされません。WordPressにログインしていないビジターの場合、ページ内のウィジェット設定は投稿のみを識別するため、同じキャッシュされたページをすべてのビジターに提供できます。新しいコメントはキャッシュをクリアしなくても表示されます。

#### ログインユーザーとSSO

プラグインでSSOが有効になっている場合、ページのHTMLにはログイン中のWordPressユーザーのSSOペイロードが含まれます。Kinstaはログインユーザーにキャッシュされたページを提供しません:

- KinstaのサーバーキャッシュはWordPressのログインCookieを検出し、それらのリクエストのキャッシュをバイパスします([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/))。
- Edge Cachingは、ユーザーがログインしている場合にキャッシュをバイパスします([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/))。

したがって、ユーザーのSSOペイロードがキャッシュされたページに保存されたり、他のビジターに提供されたりすることはありません。SSOの設定については[WordPressガイド](/guide-installation-wordpress.html)を参照してください。

#### キャッシュのクリア

プラグインのインストール、設定、または削除後はキャッシュをクリアし、キャッシュされたページに変更を反映させてください。キャッシュされたページはデフォルトで24時間後に失効します。

- MyKinstaで、`Sites > sitename > Caching > Server Caching` に移動し、`Clear cache` をクリックします。Edge Cachingが有効な場合は、`Caching > Edge Caching` でもクリアしてください。これはエッジキャッシュのみをクリアします。
- WordPressダッシュボードで、管理ツールバーの `Clear Caches` をクリックするか、左側ナビゲーションの `Kinsta Cache` ページを使用します。どちらもKinstaがサイトにインストールするKinsta MUプラグインによって提供されています。
- SSH経由でWP-CLIを使用する場合は、`wp kinsta cache purge --all` を実行します。

FastCommentsダッシュボードで行ったウィジェットのカスタマイズは、キャッシュのクリアを必要としません。ウィジェットはブラウザー内でそれらを読み込むためです。