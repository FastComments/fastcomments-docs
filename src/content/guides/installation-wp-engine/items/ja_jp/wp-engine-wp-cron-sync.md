このプラグインは、WP-Cronイベント `fastcomments_cron_hook` を使用して、FastComments上の新しいコメント、編集、削除をWordPressデータベースにコピーします。間隔は、FastCommentsプラグインページの `Advanced Settings` にある `Sync Interval` で設定します:24時間ごと(デフォルト)、1時間ごと、15分ごと、または5分ごと。大規模な初回コメントインポートも、一回限りのWP-Cronイベントを通じてバックグラウンドで継続されます。

#### WP-Cronのデフォルトの動作

デフォルトでは、WP-Cronはページがロードされたときに実行予定のイベントをチェックするため、イベントはサイトにトラフィックがある場合にのみ実行されます。WP Engineでは、イベントが予定時刻に実行されない最も一般的な原因として低トラフィックを挙げています([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/))。ページキャッシュから配信されるページビューはPHPで処理されず、WP-Cronもトリガーしないため、匿名トラフィックの大部分がキャッシュされているサイトでは、FastCommentsの同期が選択した間隔より遅れて実行されることがあります。

#### Alternate Cronの有効化

WP EngineのAlternate Cronは、サーバー上のサービスで、毎分 `wp-cron.php` をリクエストし、実行予定のイベントを実行します。プラグインが有効な各環境でこれを有効にしてください:

1. WP Engine User Portalで、`Sites` ページに移動し、環境を選択します。
2. 左側のメニューで `Utilities` をクリックします。`Advanced` ドロップダウンを展開する必要がある場合があります。
3. `Alternate cron` トグルをオンにします。

Alternate Cronは、環境の `wp-config.php` に `define( 'DISABLE_WP_CRON', true );` を設定します。この行を手動で追加しても、Alternate Cronは有効になりません。

Alternate CronはWP Engineのパスワード保護と併用できます。ただし、`wp-cron.php` が公開アクセス可能である必要があるため、Basic認証などの他の方法で保護された環境では機能しません。WP-Cronも、Basic認証の背後にあるサイトでは機能しません。

#### 同期イベントの確認

SSH経由で、WP-CLIを使用して同期イベントとその次回実行時刻を一覧表示するか、即座に実行します:

[inline-code-attrs-start title = 'FastComments同期イベントの確認'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

FastCommentsプラグインページの `Manually Sync` からも同期を開始できます。