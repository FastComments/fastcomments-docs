FastComments 模組已發佈於 [drupal.org/project/fcom](https://www.drupal.org/project/fcom)。它支援 Drupal 10 與 11,並需要 PHP 8.1 或更新版本。Composer 套件名稱為 `drupal/fcom`,模組的機器名稱為 `fastcomments`。它僅依賴核心的 `user` 與 `field` 模組。

#### 使用 Integrated Composer 新增模組

位於 Pantheon 的 `drupal-composer-managed` 上游的 Drupal 網站使用 Integrated Composer。Pantheon 會在程式碼推送時執行 `composer install`,使用已提交的 `composer.lock`,因此只需提交 `composer.json` 與 `composer.lock`。從 Drupal 管理介面安裝模組不會更新 `composer.json`,且以該方式新增的模組會在下一次建置時被移除。

1. 在 Pantheon 網站儀表板中,開啟 `Dev` 分頁,選擇 `Code`,並將連線模式設為 `Git`。
2. 點擊 `Clone with Git` 並在終端機中執行複製指令。
3. 在複製的儲存庫中,新增模組並推送變更:

[inline-code-attrs-start title = '新增 FastComments 模組'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev 環境追蹤 `master` 分支。Pantheon 會執行 Composer 並將變更部署到 Dev。

#### 在 Dev 上啟用與設定

使用 Terminus 啟用模組,或在 Dev 網站的 `Extend` (`/admin/modules`) 頁面中啟用:

[inline-code-attrs-start title = '在 Dev 上啟用模組'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

在 `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) 設定 Tenant ID、API Secret 與 SSO 模式,並將 `FastComments` 欄位新增至內容類型。這些步驟,以及將 API Secret 儲存在資料庫之外的選項,已在 [Drupal 指南](/guide-installation-drupal.html)中說明。

#### 部署至 Test 與 Live

1. 開啟 `Test` 分頁,選擇 `Deploys`,並點擊 `Deploy Code from Development to Test Environment`。
2. 開啟 `Live` 分頁,選擇 `Deploys`,並點擊 `Deploy Code from Test to Live Environment`。

部署僅移動程式碼。模組狀態與模組設定儲存在各環境的資料庫中。請在 Test 與 Live 上啟用並設定模組,或透過您的設定管理工作流程部署設定:

[inline-code-attrs-start title = '在 Live 上啟用模組'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

本模組不使用 Drupal cron,因此 Pantheon 的每小時 cron 不會影響它。小工具會在頁面被檢視時從瀏覽器中的 FastComments 載入留言。

#### Webhook URL

模組的設定頁面會顯示一個 webhook URL (`/fastcomments/webhook`),需在 [FastComments webhooks 頁面](https://fastcomments.com/auth/my-account/manage-data/webhooks)中設定,以用於留言通知電子郵件。該 URL 是根據開啟設定頁面之環境的網域所建構。請使用網站的自訂網域在 Live 上開啟設定頁面,讓 webhook 指向 Live 而非 `pantheonsite.io` 網域。