WP Engine 預設會將頁面快取 600 秒（10 分鐘）（[Manage Server and Browser Caching](https://wpengine.com/support/cache/)）。FastComments 小工具是在訪客的瀏覽器中呈現：快取的 HTML 包含一個 `<div id="fastcomments-widget">` 元素，以及一個從 `cdn.fastcomments.com`（EU 帳號為 `cdn-eu.fastcomments.com`）載入的腳本。對於未登入 WordPress 的訪客，頁面中的小工具設定僅識別該文章，因此同一個快取頁面可以提供給所有這些訪客。新留言會自動出現，無需清除快取。

#### 啟用後清除快取

在外掛啟用之前已快取的頁面，在其快取條目過期之前，仍會包含佈景主題先前的留言區塊。若要立即更新它們，請在 FastComments 設定完成後清除一次快取，使用 [Manage Server and Browser Caching](https://wpengine.com/support/cache/) 中的任一方法：

- WordPress 管理後台：點擊主選單中的 `WP Engine` 分頁，選擇 `Caching`，然後點擊 `Clear All Caches`。
- User Portal：在 `Sites` 頁面上，點擊環境名稱，在左側選單（`Manage` 下方）選擇 `Cache`，然後選擇 `Clear all caches`。

當 Edge Full Page Cache 啟用時，`Clear All Caches` 也會清除該快取。

#### 已登入使用者與 SSO

當外掛的 SSO 選項啟用時，每個頁面都會包含針對已登入 WordPress 使用者的 SSO 負載。WP Engine 的預設快取排除規則包含任何帶有名稱包含 `wordpress_` 且已設定值的 cookie 的請求，這涵蓋了 `wordpress_logged_in_` cookie，且 WP Engine 聲明[已登入使用者的工作階段會繞過頁面快取](https://wpengine.com/support/cookies-and-php-sessions/)。因此，包含某位使用者 SSO 負載的頁面不會提供給其他訪客。

相同的排除規則也適用於外掛從設定頁面發出的 REST API 請求，這些請求會隨附管理員的登入 cookie 一併傳送。

#### Edge Full Page Cache 與 CDN

Edge Full Page Cache（EFPC）會在 WP Engine 的網路上為使用 Global Edge Security 或 Advanced Network 的網域快取頁面 HTML。WP Engine 的文件指出，EFPC 不會遵守自訂的 cookie 排除規則，且在 PHP 中產生個人化內容的頁面（例如來自會員與 LMS 外掛的頁面）可能無法與其正常運作。如果該網域啟用了 EFPC 且 FastComments SSO 已開啟，請檢查已登入的頁面是否未被共用：登入 WordPress 並開啟一篇文章，然後在私人瀏覽器視窗中開啟同一篇文章。私人視窗中的小工具不得顯示您為已登入狀態。

WP Engine CDN 提供網站的靜態資源。FastComments 腳本與小工具的 API 請求會傳送至 FastComments 伺服器，而非網站的網域，因此 WP Engine CDN 不會快取它們。