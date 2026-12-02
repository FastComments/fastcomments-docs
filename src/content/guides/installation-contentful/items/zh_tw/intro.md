本指南說明如何將 FastComments 即時留言小工具新增至內容儲存於 Contentful 的網站或應用程式。

Contentful 是一個 headless CMS,本身不會渲染頁面。小工具需新增至從 Content Delivery API 取得條目並進行渲染的前端,且每個留言串都是以條目的 ID(而非其 slug 或 URL)作為關聯依據。Contentful 自身的留言功能(位於條目編輯器的 Comments 分頁)是供空間成員在編輯條目時討論之用,並不會顯示給網站訪客。

本教學課程需要一個 FastComments 帳號。[您可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)