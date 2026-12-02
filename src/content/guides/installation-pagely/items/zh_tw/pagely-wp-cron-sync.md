此插件透過 WP-Cron 事件 `fastcomments_cron_hook`，將 FastComments 的新留言、編輯與刪除操作複製到 WordPress 資料庫中。同步間隔可在 FastComments 插件頁面的 `Advanced Settings` 下的 `Sync Interval` 進行設定：每 24 小時（預設值）、每小時、每 15 分鐘或每 5 分鐘。大規模的初始留言匯入也會透過一次性的 WP-Cron 事件在背景持續進行。

#### Pagely 如何執行 WP-Cron

在 Pagely 上，WP-Cron 不會在頁面載入時執行。在 VPS 方案中，預設每三分鐘會由伺服器層級的 cron 執行 WordPress 的排程任務，且該間隔可以調整（[Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)）。無論頁面是否由快取提供，FastComments 同步都會按排程執行，最多延遲約三分鐘。無需進行任何設定變更。

WordPress 儀表板可能會顯示 `DISABLE_WP_CRON` 已設為 true 且排程任務未執行的通知。Pagely 將此通知記錄為預期行為：排程任務改由伺服器 cron 執行（[WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)）。

#### 檢查同步事件

透過 SSH，可使用 WP-CLI 列出同步事件及其下次執行時間，或立即執行：

[inline-code-attrs-start title = '檢查 FastComments 同步事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

也可以從 FastComments 插件頁面使用 `Manually Sync` 來啟動同步。