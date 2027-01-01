Document360 有一個選用的內容安全政策（CSP）設定，可限制知識庫網站能載入哪些外部資源。如果已啟用，請將 FastComments 網域加入政策中。如果未啟用，則無需進行任何變更。

1. 在知識庫入口網站中，前往 `Settings` > `Knowledge base site` > `Security`。
2. 將 `https://cdn.fastcomments.com` 加入 `Script source` 欄位。
3. 將 `https://fastcomments.com` 加入 `Frame source` 欄位。
4. 點擊 `Save`。

同一欄位中的多個網域請以逗號分隔。

對於位於 EU 區域的 FastComments 帳戶，請改用 `https://cdn-eu.fastcomments.com` 與 `https://eu.fastcomments.com`。

如果小工具沒有出現，請在文章頁面開啟瀏覽器開發者主控台，並檢查是否有提及 `Content-Security-Policy` 的訊息。