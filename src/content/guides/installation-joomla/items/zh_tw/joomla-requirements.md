- Joomla 4.4 或更新版本，包括 Joomla 5 與 6
- 在 Joomla 4.4 上需 PHP 7.4 或更新版本，在 Joomla 5 與 6 上需 PHP 8.1 或更新版本，與 Joomla 本身的要求一致
- 一個 [FastComments](https://fastcomments.com) 帳號。安全的 SSO、頁面同步與作者電子郵件功能還需要您的 API Secret。

若為 Joomla 3.9 與 3.10，請改用 [Joomla 3 套件](#joomla-3-and-k2)。

此擴充套件僅依賴 Joomla 核心。腳本透過 Joomla 的 Web Asset Manager 載入，不含任何內嵌腳本，因此小工具可在嚴格的內容安全政策（Content Security Policy）下正常運作。

`<noscript>` 備援機制會向未啟用 JavaScript 的訪客與爬蟲顯示由伺服器端渲染的留言。