ウィジェットはFastCommentsのサーバーにリクエストを送信するため、コメントアクティビティはWP Engineサイトのトラフィック統計やアクセスログには表示されません。これらはFastCommentsアカウント上で確認できます。

#### コメントアクティビティの測定

[Analyticsページ](https://fastcomments.com/auth/my-account/analytics)では、アカウントについて以下の情報が表示されます:

- `Users Online`: 現在ウィジェットを含むページを閲覧している訪問者の数。この値はリアルタイムです。
- `Top Pages`: コメント数の多いページ。`Sort by users online` を選択すると、代わりに現在の訪問者数で並べ替えられます。
- `Page Loads`: ウィジェットを含むページが開かれた回数(日別)。
- `Comments Left`: 投稿されたすべてのコメント(日別)。未承認のコメントやスパムも含まれます。
- `Votes Left`: コメントへの投票数(日別)。
- `Accounts Created`: サイトで初めてコメントしたコメント投稿者と新しいSSOユーザーの数(日別)。

日次メトリクスには最大1分の遅延があります。詳細は[サイトアナリティクス](/guide-analytics.html#analytics-site)を参照してください。

`Comments Left` と `Page Loads` を比較することで、投稿閲覧のうちコメントにつながった割合を把握できます。

管理者およびモデレーターに送信されるダイジェストメールにも、期間内の新規コメント数、承認済みコメント数、スパムコメント数、新規ユーザー数が含まれます。

#### サイト上でのアクティビティの表示

プラグインは、投稿リスト内の各投稿の横に表示されるWordPressのコメント数をFastCommentsのカウントに置き換えます。カウントはページ読み込み後にページごとに1回のリクエストで読み込まれるため、キャッシュされたアーカイブページでも最新のカウントが表示されます。

サイト全体のアクティビティを表示するウィジェットは3種類あります。それぞれショートコードとして、また `Appearance > Widgets` のウィジェットとして利用できます:

- `[fastcomments_recent_comments]` は最新のコメントを一覧表示します。詳細は[最近のコメントウィジェット](/guide-installation-wordpress.html#wordpress-recent-comments-widget)を参照してください。
- `[fastcomments_recent_discussions]` は最近コメントアクティビティのある投稿を一覧表示します。詳細は[最近のディスカッションウィジェット](/guide-installation-wordpress.html#wordpress-recent-discussions-widget)を参照してください。
- `[fastcomments_top_pages]` はコメント数の多い投稿を一覧表示します。詳細は[人気ページウィジェット](/guide-installation-wordpress.html#wordpress-top-pages-widget)を参照してください。

これらのウィジェットはブラウザ上でコンテンツを読み込むため、WP Engineのページキャッシュから配信されるページでも最新のデータが表示されます。

#### コメント投稿者の呼び戻し

FastCommentsは、誰かがコメントに返信したりメンションしたりした際に、コメント投稿者へメールで通知します。コメント投稿者は投稿を購読して、新着コメントを即時、1時間ごとのダイジェスト、または1日ごとのダイジェストで受け取ることもできます。ログイン中のコメント投稿者には、ウィジェット内のベルアイコンの下に通知が表示されます。詳細は[通知](/guide-notifications.html)を参照してください。

通知メールはFastCommentsから送信され、WordPressサイトのメール設定は使用されません。

投稿を開いている訪問者には、ページを再読み込みすることなく、新着コメント、投票、返信がリアルタイムで表示されます。

#### コメントまでの手順の削減

プラグインのSSOオプションが有効になっている場合、WordPressにログインしている訪問者はWordPressアカウントでコメントでき、別のアカウントを作成する必要はありません。SSOはFastCommentsプラグインページの `SSO Settings` で有効にできます。詳細は[メンバーシップ限定サイト(SSO)](/guide-installation-wordpress.html#wordpress-membership-sites)およびこのガイドのページキャッシュセクションにあるログインユーザーに関する注意事項を参照してください。

#### 投票(ポール)

ウィジェットのカスタマイズ設定で `Enable Polls` を有効にすると、コメントツールバーに投票ボタンが追加されます。結果は投稿を閲覧している全員に対してリアルタイムで更新されます。詳細は[投票(ポール)のドキュメント](/guide-polls.html)を参照してください。