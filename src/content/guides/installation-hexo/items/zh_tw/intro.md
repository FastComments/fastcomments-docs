本指南說明如何將 FastComments 即時留言小工具加入到以 Hexo 建置的網站文章中。

Hexo 本身不包含留言系統。佈景主題是透過各自的模板與設定來加入留言功能。本指南使用的方法是透過網站 `scripts` 資料夾中的腳本來呼叫 Hexo 的 injector API,因此無需編輯佈景主題檔案,且適用於任何佈景主題。

本教學需要一個 FastComments 帳號。[您可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)