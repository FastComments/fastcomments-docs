WordPress VIP 頁面快取預設會將 `200` 回應儲存 30 分鐘([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/))。FastComments 小工具是在訪客的瀏覽器中呈現:快取的 HTML 包含一個 `<div id="fastcomments-widget">` 元素,以及一個從 `cdn.fastcomments.com`(EU 帳號則為 `cdn-eu.fastcomments.com`)載入的腳本。對於未登入 WordPress 的訪客,頁面中的小工具設定僅識別該文章,因此同一個快取頁面可以提供給所有這些訪客。新留言會在不清除快取的情況下出現。

#### 已登入使用者與 SSO

當外掛的 SSO 選項啟用時,每個頁面都會包含針對已登入 WordPress 使用者的 SSO 負載。已登入 WordPress 使用者的請求會繞過頁面快取,因此包含某位使用者 SSO 負載的頁面不會提供給其他訪客。

同樣的規則也適用於外掛的設定頁面及其 REST API 請求,這些請求會附帶管理員的登入 cookie 傳送。

#### 設定完成後清除快取

在 FastComments 設定完成之前已快取的頁面,會在其快取項目到期前持續顯示佈景主題先前的留言區塊。若要立即更新特定頁面,請使用其中一種[頁面快取清除工具](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- WordPress 管理工具列:在登入狀態下開啟該文章,然後點擊 `Purge Page Cache`。
- WordPress 管理後台:前往 `VIP > Purge Cache`,選擇 `Purge a specific URL`,並輸入完整網址。
- VIP Dashboard:選擇環境,前往 `Performance > Cache`,輸入最多 4,000 個網址(每行一個),然後選擇 `Purge`。
- VIP-CLI:將網址傳遞給 `cache purge-url`:

[inline-code-attrs-start title = '使用 VIP-CLI 清除文章快取'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` 也提供清除整個網站快取的選項。WordPress VIP 警告,完整清除可能導致暫時的不穩定與效能問題。若不使用此功能,快取頁面會在 30 分鐘內更新。