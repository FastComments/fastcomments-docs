本指南說明如何將 FastComments 即時留言小工具新增至以 Sanity 管理內容的網站。Sanity 負責儲存內容並透過其 API 提供內容,但不會渲染公開網站,因此小工具需新增至渲染 Sanity 文件的前端應用程式中。每個留言串皆以文件的 `_id` 識別,因此當文件的 slug 或 URL 變更時,留言串仍會與文件保持關聯。

Sanity 並未為網站訪客提供留言功能。Sanity Studio 內建 Comments 功能(適用於 Growth 方案),可讓 Studio 使用者在編輯內容時對欄位與文字留言。這些留言是供內容團隊使用,不會顯示在公開網站上。

本教學需要 FastComments 帳號。[您可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)