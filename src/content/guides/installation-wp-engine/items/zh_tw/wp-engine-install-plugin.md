在 WordPress 管理後台中，前往 `Plugins > Add Plugin`，搜尋 `FastComments`，點擊 `Install Now`，然後點擊 `Activate`。此外掛程式也可以從 [wordpress.org](https://wordpress.org/plugins/fastcomments/) 下載，並透過 `Plugins > Add Plugin > Upload Plugin` 上傳。

啟用後，在管理選單中點擊 `FastComments`。設定流程會詢問您的帳號是否位於歐盟、將網站連結至 FastComments 帳號，並可上傳網站現有的 WordPress 留言。請保持設定頁面開啟，直到上傳完成。每個設定步驟，以及審核、通知與 SSO，都在 [WordPress 指南](/guide-installation-wordpress.html) 中有詳細說明。

#### WP Engine 外掛程式政策

FastComments 不在 WP Engine 的[禁止外掛程式清單](https://wpengine.com/support/disallowed-plugins/)中。WP Engine 聲明該清單是禁止外掛程式的唯一依據。

#### 網路需求

外掛程式與 FastComments 之間的所有通訊，都是從 WordPress 伺服器對外連至 `fastcomments.com`（歐盟帳號則為 `eu.fastcomments.com`）的 HTTPS 連線。留言是透過 WordPress 伺服器輪詢 FastComments 同步回 WordPress，因此 FastComments 不會對網站開啟對內連線。

外掛程式的設定頁面會呼叫網站上僅限管理員使用的 REST API 路由，路徑位於 `/wp-json/fastcomments/v1/api/`，並以 `/index.php?rest_route=/fastcomments/v1/api/...` 的形式請求。這些路由僅接受已登入管理員的請求。