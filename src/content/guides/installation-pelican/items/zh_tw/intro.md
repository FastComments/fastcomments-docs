本指南說明如何將 FastComments 即時留言小工具加入以 Pelican 建置的網站文章中。

Pelican 會產生靜態頁面，且不會儲存留言。其預設主題 `notmyidea` 內建支援 Disqus。如果您的網站使用該主題，請參閱[移除 Disqus 留言](#pelican-remove-disqus)。

本指南中的方法使用 Pelican 的 `THEME_TEMPLATES_OVERRIDES` 設定，從您專案中的資料夾擴充主題的文章範本。已安裝的主題不會被修改，因此當主題更新時，變更仍會保留。

本指南需要 FastComments 帳號。[您可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)