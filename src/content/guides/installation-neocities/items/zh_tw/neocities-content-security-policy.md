Neocities 會在每個頁面發送 `Content-Security-Policy` 標頭。此標頭限制了頁面可以載入與連線的外部資源。

在 2026 年 10 月 31 日之前，免費帳戶的政策會阻止腳本向其他網站請求資料，並阻止表單提交到其他網站。依賴其中任一功能的留言小工具在免費帳戶上無法運作。

自該日期起，免費帳戶改用較寬鬆的政策：

[inline-code-attrs-start title = 'Neocities 免費帳戶的 Content-Security-Policy'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments 的程式碼會從 `cdn.fastcomments.com` 載入一個腳本，並在由 `fastcomments.com` 提供的 iframe 中呈現留言區。此政策允許這兩項操作。無需 Supporter 方案，也無需對網站進行任何更改。

如果留言區沒有顯示，請在該頁面開啟瀏覽器開發者主控台，並檢查是否有提及 `Content-Security-Policy` 的訊息。