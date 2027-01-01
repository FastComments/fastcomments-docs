このプラグインは、WP-Cronイベント `fastcomments_cron_hook` を使用して、FastCommentsからの新規コメント、編集、削除をWordPressデータベースにコピーします。このコピーは、バックアップやWordPressのコメントを読み取るプラグインのために保持されます。コメントは訪問者にはFastCommentsから表示されるため、同期スケジュールが訪問者に見える内容に影響することはありません。

#### WordPress VIPでのCronの実行方法

WordPress VIPは、Cron Controlプラグインを使用してWP-Cronイベントを実行します。ランナーは30秒ごとに実行予定のイベントを確認し、Webリクエストを処理するコンテナとは別のコンテナでそれらを実行します。ページビューはcronをトリガーせず、`wp-cron.php` は無効化されています([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/))。

FastCommentsの同期は標準のWP-Cron関数を使用しており、Cron Controlの設定は不要です。サイトのトラフィックやページキャッシュに関係なく、スケジュールに従って実行されます。

#### 同期間隔

間隔は、FastCommentsプラグインページの `Advanced Settings` にある `Sync Interval` で設定します:

- 24時間ごと(デフォルト)
- 1時間ごと
- 15分ごと
- 5分ごと

WordPress VIPのドキュメントには、15分より短い間隔で実行されるcronイベントは[サイトのパフォーマンスに大きな影響を与える可能性がある](https://docs.wpvip.com/technical-references/code-review/vip-warnings/)と記載されています。15分以上の間隔を使用してください。

#### 初回コメントのアップロード

既存のコメントのアップロード中にセットアップページを閉じた場合、アップロードは `fastcomments_send_comments_continue_hook` フック上の一回限りのイベントを通じて継続されます。各イベントは約15秒間コメントを送信し、次のイベントをスケジュールします。これがすべてのコメントがアップロードされるまで繰り返されます。

#### 同期イベントの確認

VIP-CLIを使用すると、同期イベントとその次回実行時刻を一覧表示したり、即座に実行したりできます:

[inline-code-attrs-start title = 'FastComments同期イベントの確認'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

マルチサイトネットワークでは、`--url=<site-url>` を追加してサイトを選択してください。

同期は、FastCommentsプラグインページの `Manually Sync` から開始することもできます。FastCommentsが一時停止されている環境では、[環境とデータ同期](#wordpress-vip-environments)で説明されているように、イベントは同期せずに終了します。