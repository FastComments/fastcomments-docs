Duda 的自訂程式碼指南建議在新增自訂程式碼之前先建立網站備份，並先在獨立的測試頁面上測試程式碼。

Duda 的預覽是透過 HTTPS 執行的。FastComments 的程式碼是透過 HTTPS 載入其腳本，因此與預覽和編輯器相容。

若要在編輯器的 iframe 之外預覽頁面，請將編輯器連結更改為以下格式，其中 `xxxxx` 是您編輯器連結中的網站識別碼：

[inline-code-attrs-start title = 'Duda 預覽 URL'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

留言串是透過頁面 URL 來識別的。從預覽 URL 建立的留言串與已發佈頁面上的留言串是分開的，因此請在已發佈的網站上檢查最終結果。

Duda 支援團隊不會為自訂程式碼進行疑難排解。如遇留言小工具的問題，請聯絡 FastComments 支援團隊。