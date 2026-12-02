Pantheon 的 Global CDN 會快取完整頁面。FastComments 無需快取規則或排除設定即可與其搭配運作，無論是在 WordPress 還是 Drupal 上。

#### 匿名訪客

WordPress 外掛與 Drupal 模組會輸出一個容器元素以及一段從 `cdn.fastcomments.com` 載入並呼叫 `FastCommentsUI` 的腳本。留言是在訪客的瀏覽器中載入，而不是渲染到 HTML 中。頁面中的小工具設定對每個匿名訪客都是相同的，因此快取的頁面對所有匿名訪客都是正確的，而且新留言會在不清除快取的情況下顯示。

Drupal 模組還會在其輸出中加入 `user` 快取上下文與 `config:fastcomments.settings` 快取標籤，因此 Drupal 自身的渲染快取會依使用者區分小工具，並在模組設定儲存時使其失效。

#### 登入使用者與 SSO

啟用 SSO 後，頁面 HTML 會包含登入使用者的 SSO 負載。Global CDN 不會快取帶有 session cookie 的請求。Pantheon 的快取失效 cookie 模式清單包括([Pantheon 文件:使用 Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`,符合 Drupal 的 `SESS` 與 `SSESS` session cookie。
- `wordpress[A-Za-z0-9_]*`,符合 WordPress 的 `wordpress_logged_in_` cookie。

來自登入使用者的請求會繞過快取,因此 SSO 負載永遠不會被儲存在快取頁面中,也不會提供給其他訪客。此 cookie 清單由 Pantheon 為整個平台設定,無法針對個別網站更改。

#### 清除快取

在環境上啟用、設定或移除 FastComments 後,請清除該環境的快取:

- 在 Site Dashboard 中,開啟該環境並點擊 `Clear Caches`。這會清除該環境的快取以及 Global CDN。
- 使用 Terminus:

[inline-code-attrs-start title = '清除線上環境快取'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

從儀表板部署到 Live 時,`Clear Caches` 選項會在部署過程中一併清除快取。在 FastComments 儀表板中所做的小工具自訂不需要清除快取,因為小工具會在瀏覽器中載入這些設定。