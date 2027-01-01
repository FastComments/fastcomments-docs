在 WordPress 管理後台，前往 `Plugins > Add Plugin`，搜尋 `FastComments`，點擊 `Install Now`，然後點擊 `Activate`。在管理選單中點擊 `FastComments` 並完成設定，這會將網站連結到您的 FastComments 帳戶，並可上傳網站現有的 WordPress 留言。設定、審核、通知與 SSO 的說明請參閱 [WordPress 指南](/guide-installation-wordpress.html)。

設定完成後，外掛會將 WordPress 留言範本的輸出替換為 FastComments 小工具。這適用於所有輸出留言範本的地方，包括佈景主題的文章範本以及 Elementor 的 Post Comments 小工具。Elementor 中不會加入任何 FastComments 程式碼。

每篇文章都有自己獨立的留言串，以 WordPress 文章 ID 識別。在佈景主題範本與 Elementor 範本之間切換，或更改文章的 URL，都不會改變留言串。