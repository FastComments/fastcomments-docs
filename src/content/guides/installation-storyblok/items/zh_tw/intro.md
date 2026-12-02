本指南將 FastComments 即時留言小工具加入到內容儲存於 Storyblok 的網站或應用程式中。

Storyblok 是一個無頭(headless)CMS,並不負責渲染公開網站。小工具是加入到從 Content Delivery API 取得故事並加以渲染的前端,且每個留言串綁定的是故事的 UUID,而非其 slug 或 URL。Storyblok 自身的留言功能(從 Visual Editor 中每個欄位的留言按鈕開啟)是空間成員之間關於故事內容的討論,不會顯示給網站訪客。

本教學需要一個 FastComments 帳號。[你可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)