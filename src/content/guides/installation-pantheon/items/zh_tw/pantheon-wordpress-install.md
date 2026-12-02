在 Pantheon 上，程式碼只能在 Dev 環境(以及 Multidev 環境)中新增或修改。Test 和 Live 透過部署接收程式碼，其程式碼是唯讀的。從 WordPress 儀表板安裝外掛僅在 SFTP 連線模式下的 Dev 環境中可行。如果 WordPress 要求輸入 FTP 憑證，表示環境或連線模式有誤。

#### 在 Dev 上安裝

1. 在 Pantheon 網站儀表板中，開啟 `Dev` 分頁，選擇 `Code`,並將連線模式設定為 `SFTP`。
2. 點擊 `Site Admin` 以開啟 Dev 的 WordPress 儀表板。
3. 前往 `Plugins > Add New`,搜尋 `FastComments`,然後點擊 `Install Now`。
4. 返回網站儀表板，檢視待處理的變更，輸入提交訊息，然後點擊 `Commit`。

此外掛也可從 [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) 取得。基於 Pantheon 的 `wordpress-composer-managed` upstream 的網站則改用 Composer 新增外掛，來源為網站 `composer.json` 中設定的 WordPress.org 鏡像(WPackagist 或 WP Packages)。

#### 部署到 Test 和 Live

1. 開啟 `Test` 分頁，選擇 `Deploys`,然後點擊 `Deploy Code from Development to Test Environment`。
2. 開啟 `Live` 分頁，選擇 `Deploys`,然後點擊 `Deploy Code from Test to Live Environment`。

外掛啟用狀態儲存在資料庫中，而每個環境都有自己的資料庫。請在每個需要 FastComments 的環境中，從該環境 WordPress 儀表板的 `Plugins` 啟用外掛。

使用 Terminus 執行相同步驟：

[inline-code-attrs-start title = '使用 Terminus 安裝與部署'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### 在 Live 上執行設定

在 Live 網站的 WordPress 左側導覽中點擊 `FastComments`,並依照設定步驟操作。Live 資料庫保存著網站目前的留言，因此請在該環境執行設定，將留言上傳至 FastComments。設定流程請參閱 [WordPress 指南](/guide-installation-wordpress.html)。

#### 網路需求

此外掛發出的所有請求，都是從 Pantheon 對 `fastcomments.com` 的外連 HTTPS 請求(EU 帳戶則是對 `eu.fastcomments.com`)。位於 `/wp-json/fastcomments/v1/api/` 下的外掛 REST 路由由外掛的管理頁面使用，且需要管理員權限。