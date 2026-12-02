#### Kinsta 網域

FastComments 只會在您帳戶的[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中列出的網域上載入。請新增網站提供服務的每個網域：

- 網站的自訂網域，例如 `example.com`。
- 臨時網域 `sitename.kinsta.cloud`（如果訪客或測試人員會使用它）。它列在 MyKinsta 中網站的 `Domains` 頁面下。
- 測試環境網域（如果您在測試環境上測試 FastComments）。標準測試環境使用 `stg-sitename-environmentname.kinsta.cloud`，進階測試環境使用 `env-sitename-environmentname.kinsta.cloud`。較舊的測試環境可能使用 `staging-sitename.kinsta.cloud`。

#### 測試環境

Kinsta 測試環境是正式網站的副本。Kinsta 的全頁快取在測試環境中預設為停用，且正式環境的伺服器 cron 排程工作在測試環境中不會執行（[Kinsta 文件：測試環境](https://kinsta.com/docs/wordpress-hosting/staging-environment/)）。

當測試環境是從已執行 FastComments 的正式網站建立時，複製的資料庫會包含外掛的設定以及連結到您 FastComments 帳戶的權杖。

外掛是透過文章 ID（而非網域）來識別文章的留言串。測試環境副本上的文章會顯示與正式網站上該文章相同的留言串，而在測試環境上發布的留言也會出現在正式網站上。請在 FastComments 審核儀表板中刪除測試留言。

複製的權杖讓測試環境網站可以使用相同的帳戶執行自己的留言同步。當測試環境未在測試時，請停用該外掛。停用它會從測試環境資料庫中移除權杖並停止該處的同步。這不會影響正式網站。

#### 將測試環境推送至正式環境

Kinsta 可以將檔案、資料庫或兩者從測試環境推送至正式環境。推送資料庫會取代正式資料庫，且自測試環境建立以來在正式網站上所做的留言與其他變更將會遺失。

若要將 FastComments 外掛從測試環境移至正式環境，請僅推送 `Files`，然後在正式網站上啟用外掛並執行 FastComments 設定。在正式環境上執行設定會上傳正式網站目前的留言。