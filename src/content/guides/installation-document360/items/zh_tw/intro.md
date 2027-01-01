本指南使用網站的 custom JavaScript 設定，將 FastComments 即時留言小工具加入 Document360 知識庫網站的文章中。

Document360 知識庫網站是一個單頁應用程式（SPA）。當讀者開啟另一篇文章時，只會替換文章內容，頁面不會重新載入。本指南中的程式碼會在 Document360 的 `articleload` 事件上執行，因此每篇文章都會顯示自己的留言串。

新增 custom JavaScript 需要一個具有知識庫入口網站管理員層級存取權限的使用者帳號。

Document360 內建了 Disqus 與 Commento 留言系統的整合。如果其中之一已啟用，請依照[步驟 1](#document360-turn-off-existing-comments) 的說明將其關閉。

本指南需要一個 FastComments 帳號。[您可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)