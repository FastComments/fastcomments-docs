このプラグインは、WP-Cronイベント `fastcomments_cron_hook` を使用して、FastCommentsからWordPressデータベースへコメントをコピーします。このコピーはバックアップや、WordPressのコメントを読み取る他のプラグインのために保持されます。訪問者にはFastCommentsからコメントが表示されるため、同期スケジュールは訪問者に表示される内容に影響しません。

#### 同期間隔

プラグインの `Advanced Settings` ページにある `Sync Interval` 設定で、同期の実行頻度を選択できます:

- 24時間ごと(デフォルト)
- 1時間ごと
- 15分ごと
- 5分ごと

#### KinstaでのWP-Cronの実行方法

Kinstaでは、すべてのサイトで15分ごとにWP-Cronを実行するサーバークロンジョブが実行されます([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/))。また、WordPressは `wp-config.php` で `DISABLE_WP_CRON` が `true` に設定されていない限り、WordPressに到達したページリクエストの際にもWP-Cronを実行します。Kinstaのページキャッシュから配信されるページはWordPressに到達しません。

サーバークロンがあるため、毎日、毎時、15分の間隔は追加設定なしでスケジュール通りに実行されます。5分の間隔は、WP-Cronが実行される頻度でのみ実行されます。Kinstaサポートはサイトのサーバークロンの間隔を短縮できますが、Kinstaで許容されるサーバークロンジョブの最小間隔は5分です([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/))。

#### 初回コメントのアップロード

セットアップ中、プラグインはセットアップページが開いている間に、既存のWordPressコメントをFastCommentsへアップロードします。アップロードが完了する前にセットアップページを閉じた場合でも、アップロードは一回限りのWP-Cronイベントを通じて継続され、WP-Cronが実行されるたびに進行します。つまり、Kinstaのサーバークロンにより15分ごと、またはWordPressに到達したリクエストがあればそれより早く進行します。アップロードが完了するまでセットアップページを開いたままにしてください。

#### 同期の手動実行

同期は、[WordPressガイド](/guide-installation-wordpress.html)で説明されているように、プラグインのダッシュボードから `Manually Sync` を使用していつでも開始できます。SSH経由では、WP-CLIでイベントを直接実行できます:

[inline-code-attrs-start title = 'WP-CLIでFastCommentsの同期を実行する'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]