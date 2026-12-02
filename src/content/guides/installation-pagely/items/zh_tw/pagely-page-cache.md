PressCACHE 是 Pagely 基於 NGINX 的頁面快取。FastComments 小工具是在訪客的瀏覽器中渲染的:快取的 HTML 包含一個 `<div id="fastcomments-widget">` 元素,以及一個從 `cdn.fastcomments.com`(EU 帳號為 `cdn-eu.fastcomments.com`)載入的腳本。對於未登入 WordPress 的訪客,頁面中的小工具設定僅識別文章本身,因此同一個快取頁面可以提供給所有這些訪客。新留言會自動出現,無需清除快取。

#### 啟用後清除快取

在外掛啟用之前快取的頁面仍包含佈景主題先前的留言區塊。當文章被修改或發佈時,PressCACHE 會[自動清除相關頁面](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work),但啟用外掛並不會修改任何文章。請在 FastComments 設定完成後,依照 Pagely 的[清除說明](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site)中的任一方法,清除所有快取頁面一次:

- WordPress 管理後台:點擊 `Pagely`,然後點擊 `App Dashboard`,再按下 `Purge All Caches + CDN`。
- Atomic 控制面板:點擊左側選單中的 `Apps`,選擇該應用程式,點擊應用程式名稱下方的 CDN 圖示,然後點擊 `Purge Cache`。`Last Purged` 日期會更新為目前時間。
- 透過 SSH 使用 WP-CLI,在網站的主目錄中執行([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = '清除 Pagely 頁面快取與 CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### 已登入使用者與 SSO

當外掛的 SSO 選項啟用時,每個頁面都會包含針對已登入 WordPress 使用者的 SSO 資料。PressCACHE 不會將快取頁面提供給已登入 WordPress 的訪客([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)),因此包含某位使用者 SSO 資料的頁面不會提供給其他訪客。

Pagely 可以設定[自訂快取鍵](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules),包括為已登入使用者提供快取頁面的鍵。在啟用 FastComments SSO 的情況下,請勿使用為已登入使用者快取頁面的規則。

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) 提供網站的靜態資源,例如 CSS、JavaScript、圖片與字型。FastComments 腳本與小工具的 API 請求會傳送至 FastComments 的伺服器,而非網站的網域,因此 PressCDN 不會快取這些內容。