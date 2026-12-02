Kinsta 在伺服器層級快取完整頁面，並在啟用 Edge Caching 時於 Cloudflare 的網路上進行快取。FastComments 可與這兩種快取搭配運作，無需任何排除規則或快取規則。

#### 匿名訪客

該外掛會輸出一個 `<div id="fastcomments-widget">` 元素，以及一個從 `cdn.fastcomments.com` 載入並呼叫 `FastCommentsUI` 的腳本。留言是在訪客的瀏覽器中載入的，而不是渲染進 HTML 中。對於未登入 WordPress 的訪客，頁面中的小工具設定僅識別該文章，因此同一個快取頁面可以提供給所有這些訪客。新留言會自動出現，無需清除快取。

#### 已登入使用者與 SSO

當外掛中啟用 SSO 時，頁面 HTML 會包含已登入 WordPress 使用者的 SSO 負載。Kinsta 不會向已登入的使用者提供快取頁面：

- Kinsta 的伺服器快取會偵測 WordPress 的登入 Cookie，並對這些請求繞過快取（[Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)）。
- Edge Caching 會在使用者已登入的情況下繞過快取（[Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)）。

因此，使用者的 SSO 負載永遠不會被儲存在快取頁面中，也不會提供給其他訪客。SSO 的設定說明請參閱 [WordPress 指南](/guide-installation-wordpress.html)。

#### 清除快取

在安裝、設定或移除外掛後，請清除快取，以便快取頁面能反映這些變更。快取頁面預設會在 24 小時後過期。

- 在 MyKinsta 中，前往 `Sites > sitename > Caching > Server Caching` 並點擊 `Clear cache`。如果啟用了 Edge Caching，也請在 `Caching > Edge Caching` 下清除，這只會清除邊緣快取。
- 在 WordPress 儀表板中，點擊管理工具列中的 `Clear Caches`，或使用左側導覽中的 `Kinsta Cache` 頁面。這兩者皆由 Kinsta MU 外掛提供，Kinsta 會在其網站上安裝此外掛。
- 透過 SSH 使用 WP-CLI，執行 `wp kinsta cache purge --all`。

在 FastComments 儀表板中對小工具所做的自訂不需要清除快取，因為小工具會在瀏覽器中載入這些自訂內容。