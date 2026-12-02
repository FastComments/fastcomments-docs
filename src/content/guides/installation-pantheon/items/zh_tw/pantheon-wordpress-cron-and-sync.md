此插件透過 WP-Cron 事件 `fastcomments_cron_hook` 將 FastComments 的留言複製回 WordPress 資料庫。此複本是為了備份以及供讀取 WordPress 留言的其他插件使用。留言是從 FastComments 顯示給訪客,因此同步排程不會影響訪客所見的內容。

#### 同步間隔

在插件的 `Advanced Settings` 頁面中,透過 `Sync Interval` 設定選擇同步執行的頻率:

- 每 24 小時(預設)
- 每小時
- 每 15 分鐘
- 每 5 分鐘

#### Pantheon 如何執行 WP-Cron

Pantheon 的 WordPress upstream 會在頁面請求時停用 WP-Cron。Pantheon Cron 改為在每個環境上每小時執行一次 `wp cron event run --due-now`。它不會在閒置且已停止運作的環境上執行,且每次 cron 執行最多需要 180 秒([Pantheon 文件:WordPress 的 Cron](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron))。

`Every 24 hours` 和 `Every hour` 間隔會依照 Pantheon Cron 的排程執行。`Every 15 minutes` 和 `Every 5 minutes` 間隔最多每小時執行一次,除非有外部服務呼叫網站的 cron。若要更頻繁地執行 cron,Pantheon 的文件說明如何在 `wp-config.php` 中、於 `wp-config-pantheon.php` 的 `require_once` 之上停用 WP-Cron,並由外部 cron 服務呼叫 `https://example.com/wp-cron.php?doing_wp_cron`,例如每 15 分鐘一次。

在 WordPress Multisite 上,Pantheon Cron 預設為停用,標準 WP-Cron 會在頁面請求時執行。

#### 初始留言上傳

在設定期間,插件會在設定頁面開啟時,將現有的 WordPress 留言上傳至 FastComments。如果上傳完成前關閉設定頁面,上傳會透過一次性 WP-Cron 事件繼續進行,而在 Pantheon 上這些事件會透過 Pantheon Cron 每小時執行一次。請保持設定頁面開啟,直到上傳完成。

#### 手動執行同步

可隨時從插件儀表板使用 `Manually Sync` 啟動同步,如 [WordPress 指南](/guide-installation-wordpress.html)所述。使用 Terminus 時,可執行環境中到期的 WP-Cron 事件:

[inline-code-attrs-start title = '使用 Terminus 執行到期的 Cron 事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]