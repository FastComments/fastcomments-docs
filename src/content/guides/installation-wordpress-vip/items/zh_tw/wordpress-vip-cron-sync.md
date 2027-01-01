該外掛透過 WP-Cron 事件 `fastcomments_cron_hook`，將 FastComments 的新留言、編輯與刪除複製到 WordPress 資料庫中。此複本是為了備份以及供讀取 WordPress 留言的外掛使用。留言是從 FastComments 顯示給訪客，因此同步排程不會影響訪客所見的內容。

#### WordPress VIP 如何執行 Cron

WordPress VIP 使用 Cron Control 外掛來執行 WP-Cron 事件。一個執行器每 30 秒檢查一次到期的事件，並在與處理網頁請求分開的容器中執行它們。頁面瀏覽不會觸發 cron，且 `wp-cron.php` 已被停用（[WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)）。

FastComments 同步使用標準的 WP-Cron 函式，不需要任何 Cron Control 設定。無論網站流量或頁面快取如何，它都會按排程執行。

#### 同步間隔

間隔可在 FastComments 外掛頁面的 `Advanced Settings` 下的 `Sync Interval` 設定：

- 每 24 小時（預設）
- 每小時
- 每 15 分鐘
- 每 5 分鐘

WordPress VIP 的文件指出，執行頻率高於每 15 分鐘一次的 cron 事件[可能會顯著影響網站效能](https://docs.wpvip.com/technical-references/code-review/vip-warnings/)。請使用 15 分鐘或更長的間隔。

#### 初始留言上傳

如果在現有留言上傳期間關閉設定頁面，上傳會透過 `fastcomments_send_comments_continue_hook` 鉤子上的一次性事件繼續進行。每個事件會傳送留言約 15 秒，然後排定下一個事件，直到所有留言都上傳完畢。

#### 檢查同步事件

使用 VIP-CLI，可以列出同步事件及其下次執行時間，或立即執行它：

[inline-code-attrs-start title = '檢查 FastComments 同步事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

在多站點網路上，請加上 `--url=<site-url>` 以選擇站點。

也可以從 FastComments 外掛頁面透過 `Manually Sync` 啟動同步。在 FastComments 被暫停的環境中，該事件會直接結束而不進行同步，如[環境與資料同步](#wordpress-vip-environments)所述。