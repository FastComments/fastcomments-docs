FastComments 小工具僅會在您帳戶的[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中列出的網域上載入。請新增網站開啟時所在的每個網域。

#### 環境網域

WP Engine 網站可以擁有 Production、Staging 和 Development 環境。每個環境都有一個格式為 `environmentname.wpenginepowered.com` 的預設網域（[管理網站與環境](https://wpengine.com/support/environments/)）。請在網域設定頁面上新增以下內容：

- Production 環境的自訂網域，例如 `example.com` 和 `www.example.com`。
- 每個啟用外掛的 staging 或 development 環境的 `environmentname.wpenginepowered.com` 網域。
- Production 環境的 `environmentname.wpenginepowered.com` 網域（如果在自訂網域指向該網站之前，網站是透過該網域開啟的）。

#### 複製環境

在 User Portal 中使用 `Push to` 或 `Pull from` 建立的副本，當您選擇 `Full`，或選擇 `Custom` 並選取資料庫資料表時，會包含資料庫（[複製環境](https://wpengine.com/support/copy-site/)）。資料庫包含 FastComments 外掛的設定，因此從 production 複製而來的 staging 環境會使用相同的 FastComments 帳戶，並載入與 production 相同的留言串，因為外掛是透過 WordPress 文章 ID 來識別每個留言串。在 staging 上發佈的留言會出現在 production 網站上。測試完成後，請從 FastComments 審核頁面移除測試留言。

複製的資料庫也包含將外掛連接到 FastComments 的權杖（token），因此副本會使用相同的帳戶執行自己的留言同步。當 staging 和 development 環境未在測試時，請停用該外掛。停用外掛會從該環境的資料庫中移除權杖，並停止該環境的同步。這不會影響 production 網站。

WP Engine 的設定（例如快取排除項目）不會在環境之間複製。請分別檢查每個環境的 `Alternate cron` 開關。