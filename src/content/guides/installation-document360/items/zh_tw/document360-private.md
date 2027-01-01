Document360 的 `Private` 和 `Mixed` 讀者存取設定控制誰可以開啟文章。它們並不控制對其留言的存取權限，因為留言是儲存在 FastComments 中的。預設情況下，FastComments 中的留言資料是公開可用的。

本指南中的程式碼不會將已登入的 Document360 讀者傳遞給 FastComments。私人知識庫的讀者與公開知識庫的讀者以相同的方式留言。

FastComments 可以透過單一登入（SSO）驗證留言者身分，並可將留言的讀取和寫入限制為 SSO 使用者。安全的 SSO 需要一個為每位使用者建立簽署負載的伺服器。FastComments 並未為 Document360 提供現成的 SSO 整合。

請參閱 [SSO 文件](/guide-customizations-and-configuration.html#sso) 與 [要求 SSO 才能檢視留言](/guide-customizations-and-configuration.html#sso-require-to-view-comments)。