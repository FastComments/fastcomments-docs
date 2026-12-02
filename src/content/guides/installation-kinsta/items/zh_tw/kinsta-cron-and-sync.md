此外掛會透過 WP-Cron 事件 `fastcomments_cron_hook`，將 FastComments 的留言複製回 WordPress 資料庫。此複本是為了備份以及供讀取 WordPress 留言的外掛使用。訪客看到的留言來自 FastComments，因此同步排程不會影響訪客所見的內容。

#### 同步間隔

在外掛的 `Advanced Settings` 頁面中，透過 `Sync Interval` 設定選擇同步執行的頻率：

- 每 24 小時（預設）
- 每小時
- 每 15 分鐘
- 每 5 分鐘

#### Kinsta 如何執行 WP-Cron

Kinsta 會在每個網站上執行伺服器 cron 作業，每 15 分鐘執行一次 WP-Cron（[Kinsta：如何停用 WP-Cron](https://kinsta.com/blog/disable-wp-cron/)）。除非在 `wp-config.php` 中將 `DISABLE_WP_CRON` 設為 `true`，否則 WordPress 也會在到達 WordPress 的頁面請求期間執行 WP-Cron。由 Kinsta 頁面快取提供的頁面不會到達 WordPress。

有了伺服器 cron，每日、每小時和 15 分鐘的間隔都能按排程執行，無需額外設定。5 分鐘間隔的執行頻率僅取決於 WP-Cron 的執行頻率。Kinsta 支援團隊可以為網站降低伺服器 cron 的間隔，而 Kinsta 允許的伺服器 cron 作業最小間隔為 5 分鐘（[Kinsta 文件：Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)）。

#### 初始留言上傳

在設定期間，只要設定頁面保持開啟，外掛就會將現有的 WordPress 留言上傳至 FastComments。如果上傳完成前關閉了設定頁面，上傳會透過一次性的 WP-Cron 事件繼續進行，因此每次 WP-Cron 執行時都會推進：每 15 分鐘由 Kinsta 的伺服器 cron 執行，或在到達 WordPress 的請求時更早執行。請保持設定頁面開啟，直到上傳完成。

#### 手動執行同步

可隨時從外掛儀表板透過 `Manually Sync` 啟動同步，如 [WordPress 指南](/guide-installation-wordpress.html)所述。透過 SSH，WP-CLI 可以直接執行該事件：

[inline-code-attrs-start title = '使用 WP-CLI 執行 FastComments 同步'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]