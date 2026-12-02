Kinsta 網站使用標準的 WordPress 外掛安裝程式。MyKinsta 可以更新、啟用及停用已安裝的外掛，但新外掛需從 WordPress 安裝。

#### 從 WordPress 安裝

1. 登入該網站的 WordPress 儀表板。
2. 前往 `Plugins > Add New` 並搜尋 `FastComments`。
3. 點擊 `Install Now`，然後點擊 `Activate`。

此外掛也可以從 [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) 下載，並透過 `Plugins > Add New > Upload Plugin` 上傳。

FastComments 不在 Kinsta 的[禁用與不相容外掛清單](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/)中，因此 Kinsta 不會阻止其安裝。

#### 執行設定

在 WordPress 左側導覽中點擊 `FastComments` 並依照設定步驟操作。設定過程會建立或連結您的 FastComments 帳戶，詢問帳戶是否託管於 EU，並可上傳現有的 WordPress 留言。相關步驟在 [WordPress 指南](/guide-installation-wordpress.html)中有詳細說明。

請在正式環境上執行設定，該環境保存著網站目前的留言。在 Kinsta 測試環境上測試之前，請先參閱 `Staging Environments and Domains`。

#### 網路需求

外掛發出的所有請求都是從 Kinsta 伺服器到 `fastcomments.com` 的對外 HTTPS 請求，EU 帳戶則是連向 `eu.fastcomments.com`。外掛在 `/wp-json/fastcomments/v1/api/` 下的 REST 路由由外掛的管理頁面使用，且需要管理員權限。無需任何對內防火牆規則或 Kinsta 設定變更。