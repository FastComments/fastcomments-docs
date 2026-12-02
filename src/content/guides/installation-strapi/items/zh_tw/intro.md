本指南說明如何將 FastComments 即時留言小工具加入到以 Strapi 管理內容的網站。Strapi 是一個無頭(headless)CMS,不會渲染頁面,因此小工具需加入到渲染 Strapi 內容條目的前端應用程式中。每個留言串以條目的 `documentId` 識別,因此即使條目的 slug 或 URL 變更,留言串仍會與該條目保持關聯。

Strapi 本身並未提供供網站訪客使用的留言系統。Strapi Marketplace 上有列出相關的第三方外掛,例如 Comments(`strapi-plugin-comments`,由 Sensinum 維護),它會將留言以內容類型的形式儲存在 Strapi 資料庫中。FastComments 則是將留言儲存在 FastComments 的伺服器上,且不需要安裝任何 Strapi 外掛。

本教學需要一個 FastComments 帳號。[你可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)