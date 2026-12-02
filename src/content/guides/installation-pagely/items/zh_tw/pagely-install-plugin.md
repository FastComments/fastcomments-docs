在 WordPress 管理後台中，前往 `Plugins > Add Plugin`，搜尋 `FastComments`，點擊 `Install Now`，然後點擊 `Activate`。此外掛程式也可以從 [wordpress.org](https://wordpress.org/plugins/fastcomments/) 下載，並透過 `Plugins > Add Plugin > Upload Plugin` 上傳。

啟用後，在管理選單中點擊 `FastComments`。設定流程會詢問您的帳戶是否位於歐盟、將網站連結至 FastComments 帳戶，並可上傳網站現有的 WordPress 留言。請保持設定頁面開啟，直到上傳完成。每個設定步驟，以及審核、通知和 SSO，都在 [WordPress 指南](/guide-installation-wordpress.html) 中有詳細說明。

#### Pagely 外掛程式政策

FastComments 不在 Pagely 的[禁止使用的外掛程式清單](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed)中。

Pagely 會[自動更新 WordPress 外掛程式](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates)，因此 FastComments 外掛程式的新版本會自動安裝，無需手動更新。

#### 網路需求

外掛程式與 FastComments 之間的所有通訊，都是從 WordPress 伺服器對外連線至 `fastcomments.com`（歐盟帳戶則為 `eu.fastcomments.com`）的 HTTPS 連線。留言是透過 WordPress 伺服器輪詢 FastComments 同步回 WordPress 的，因此 FastComments 不會對網站開啟對內連線。Pagely 僅針對[來自外部系統的對內連線](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM)才需要提交支援單並在其 WAF 中加入 IP 白名單，因此 FastComments 無需向 Pagely 支援團隊提出請求。