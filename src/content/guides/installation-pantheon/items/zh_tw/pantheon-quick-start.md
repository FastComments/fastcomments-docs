程式碼是在 Dev 環境中新增，然後部署到 Test 和 Live。每個環境都有自己的資料庫，因此外掛或模組需要在每個環境中分別啟用和設定。

#### WordPress

1. 將 Dev 環境設為 SFTP 連線模式，在 Dev 網站的 WordPress 儀表板中透過 `Plugins > Add New` 安裝 FastComments 外掛，並在 Pantheon Site Dashboard 中提交變更。
2. 將程式碼部署到 Test 和 Live，並在 Live 上啟用外掛。
3. 在 Live 上執行 FastComments 設定。
4. (可選) 在外掛的 `Advanced Settings` 中選擇 `Every hour` 作為 `Sync Interval`。Pantheon Cron 每小時執行一次 WP-Cron。

#### Drupal

1. 在網站儲存庫的本機複本中，執行 `composer require drupal/fcom`，提交 `composer.json` 和 `composer.lock`，並推送至 Dev。
2. 使用 `terminus drush <site>.dev -- en fastcomments -y` 啟用模組，並在 `/admin/config/content/fastcomments` 進行設定。
3. 將程式碼部署到 Test 和 Live，然後在每個環境中啟用並設定模組。

#### 兩者皆適用

在[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中新增網站的自訂網域以及您使用的 `pantheonsite.io` 網域。無需更改任何 Global CDN 設定。