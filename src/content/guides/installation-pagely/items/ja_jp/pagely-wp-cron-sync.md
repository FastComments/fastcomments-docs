このプラグインは、新しいコメント、編集、削除を WP-Cron イベント `fastcomments_cron_hook` を通じて FastComments から WordPress データベースへコピーします。間隔は FastComments プラグインページの `Advanced Settings` にある `Sync Interval` で設定します:24時間ごと(デフォルト)、1時間ごと、15分ごと、または5分ごと。大規模な初回コメントインポートも、一回限りの WP-Cron イベントを通じてバックグラウンドで継続されます。

#### Pagely での WP-Cron の実行方法

Pagely では、WP-Cron はページロード時には実行されません。VPS プランでは、サーバーレベルの cron がデフォルトで3分ごとに WordPress の予約タスクを実行し、間隔は調整可能です([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms))。FastComments の同期は、ページがキャッシュから配信されているかどうかに関係なく、予定時刻から約3分以内にスケジュール通りに実行されます。設定の変更は不要です。

WordPress ダッシュボードに、`DISABLE_WP_CRON` が true に設定されており予約タスクが実行されていないという通知が表示される場合があります。Pagely はこの通知を想定された動作として説明しています。予約タスクは代わりにサーバーの cron によって実行されます([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings))。

#### 同期イベントの確認

SSH 経由で WP-CLI を使用して同期イベントとその次回実行時刻を一覧表示するか、即座に実行します:

[inline-code-attrs-start title = 'FastComments 同期イベントの確認'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

同期は、FastComments プラグインページの `Manually Sync` から開始することもできます。