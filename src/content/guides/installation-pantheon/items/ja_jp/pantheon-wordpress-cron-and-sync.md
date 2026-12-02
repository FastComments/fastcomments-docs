このプラグインは、WP-Cronイベント `fastcomments_cron_hook` を使用して、FastCommentsからWordPressデータベースへコメントをコピーします。このコピーはバックアップや、WordPressのコメントを読み取る他のプラグインのために保持されます。訪問者にはFastCommentsからコメントが表示されるため、同期スケジュールが訪問者の見る内容に影響することはありません。

#### 同期間隔

プラグインの `Advanced Settings` ページにある `Sync Interval` 設定で、同期の実行頻度を選択できます:

- 24時間ごと(デフォルト)
- 1時間ごと
- 15分ごと
- 5分ごと

#### PantheonでのWP-Cronの実行方法

PantheonのWordPressアップストリームは、ページリクエスト時のWP-Cronを無効にしています。代わりに、Pantheon Cronが各環境で `wp cron event run --due-now` を1時間に1回実行します。アイドル状態でスピンダウンした環境では実行されず、cronの実行には最大180秒かかる場合があります([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron))。

`Every 24 hours` と `Every hour` の間隔は、Pantheon Cronでスケジュール通りに実行されます。`Every 15 minutes` と `Every 5 minutes` の間隔は、外部サービスがサイトのcronを呼び出さない限り、最大でも1時間に1回の実行となります。より頻繁にcronを実行するには、Pantheonのドキュメントに従い、`wp-config-pantheon.php` の `require_once` より上の `wp-config.php` でWP-Cronを無効にし、外部のcronサービスから `https://example.com/wp-cron.php?doing_wp_cron` を呼び出します(例:15分ごと)。

WordPressマルチサイトでは、Pantheon Cronはデフォルトで無効になっており、標準のWP-Cronがページリクエスト時に実行されます。

#### 初回コメントのアップロード

セットアップ中、プラグインはセットアップページが開いている間に、既存のWordPressコメントをFastCommentsへアップロードします。アップロードが完了する前にセットアップページを閉じた場合、アップロードは1回限りのWP-Cronイベントを通じて継続されますが、PantheonではPantheon Cronにより1時間に1回実行されます。アップロードが完了するまで、セットアップページを開いたままにしてください。

#### 同期の手動実行

同期は、[WordPressガイド](/guide-installation-wordpress.html)に記載されているように、プラグインダッシュボードから `Manually Sync` を使用していつでも開始できます。Terminusを使用する場合は、環境の期限が来ているWP-Cronイベントを実行します:

[inline-code-attrs-start title = 'Terminusで期限到来のCronイベントを実行'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]