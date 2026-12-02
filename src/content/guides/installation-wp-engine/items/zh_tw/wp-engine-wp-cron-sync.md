此插件透過 WP-Cron 事件 `fastcomments_cron_hook` 將 FastComments 的新留言、編輯與刪除複製到 WordPress 資料庫中。同步間隔可在 FastComments 插件頁面的 `Advanced Settings` 下的 `Sync Interval` 設定：每 24 小時(預設)、每小時、每 15 分鐘或每 5 分鐘。大量的初始留言匯入也會透過一次性的 WP-Cron 事件在背景持續進行。

#### 預設 WP-Cron 行為

預設情況下,WP-Cron 會在頁面載入時檢查到期的事件,因此事件只會在網站有流量時執行。WP Engine 文件指出低流量是事件錯過排程時間最常見的原因([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/))。由頁面快取提供的頁面瀏覽不會經過 PHP 處理,也不會觸發 WP-Cron,因此在大多數匿名流量都被快取的網站上,FastComments 的同步可能會晚於所選的間隔執行。

#### 啟用 Alternate Cron

WP Engine 的 Alternate Cron 是伺服器上的一項服務,每分鐘會請求一次 `wp-cron.php` 並執行到期的事件。請在插件啟用的每個環境中啟用它:

1. 在 WP Engine User Portal 中,前往 `Sites` 頁面並選擇環境。
2. 點擊左側選單中的 `Utilities`。您可能需要展開 `Advanced` 下拉選單。
3. 開啟 `Alternate cron` 切換開關。

Alternate Cron 會在環境的 `wp-config.php` 中設定 `define( 'DISABLE_WP_CRON', true );`。手動加入該行並不會啟用 Alternate Cron。

Alternate Cron 可與 WP Engine 的密碼保護搭配使用。它無法在使用其他保護方法(例如基本驗證)的環境上運作,因為 `wp-cron.php` 必須保持可公開存取。WP-Cron 也無法在基本驗證保護的網站上運作。

#### 檢查同步事件

透過 SSH,使用 WP-CLI 列出同步事件及其下次執行時間,或立即執行:

[inline-code-attrs-start title = '檢查 FastComments 同步事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

也可以從 FastComments 插件頁面使用 `Manually Sync` 手動啟動同步。