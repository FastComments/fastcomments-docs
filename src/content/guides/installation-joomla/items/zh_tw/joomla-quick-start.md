這是 Joomla 安裝說明的「快速摘要」版本。

1. 從[最新版本](https://github.com/FastComments/fastcomments-joomla/releases/latest)下載 `pkg_fastcomments-<version>.zip`。
2. 在 Joomla 管理後台，前往 `System > Install > Extensions` 並上傳該 ZIP 檔案。
3. 依照確認訊息中的連結前往外掛設定。外掛在安裝時即已啟用。
4. 輸入您在 [Settings > API/SSO](https://fastcomments.com/auth/my-account/api)（[EU](https://eu.fastcomments.com/auth/my-account/api)）中的 Tenant ID 並儲存。
5. 開啟您網站上的任何文章。留言會顯示在內容下方。

若要讓 Joomla 使用者登入留言系統，請同時輸入您的 API Secret 並將 **SSO Mode** 設定為 **Secure**。此套件還會安裝四個模組（Widget、Recent Comments、Recent Discussions 與 Top Pages），您可以將它們放置在任何模板位置。

原始碼與版本發布位於 [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla)。