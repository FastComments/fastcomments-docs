本指南說明如何將 FastComments 即時留言小工具新增至 Wagtail 網站。小工具程式碼會放置在頁面範本所引入的 Django 範本中，因此每個 Wagtail 頁面都會擁有自己的留言串。

Wagtail 內建的留言功能是供在管理後台工作的編輯者使用，並不會為公開網站新增留言。請參閱 [Wagtail Admin Comments](#wagtail-admin-comments)。

安裝需要存取專案的範本。選用的每頁面設定還需要修改頁面模型並執行資料庫遷移。

本指南需要 FastComments 帳號。[您可以在這裡建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)