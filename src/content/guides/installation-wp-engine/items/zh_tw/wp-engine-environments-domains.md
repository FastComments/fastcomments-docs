FastComments 小工具只會載入於您帳戶[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中列出的網域。請新增網站開啟時使用的每個網域。

#### 環境網域

WP Engine 網站可以擁有 Production、Staging 和 Development 環境。每個環境都有一個格式為 `environmentname.wpenginepowered.com` 的預設網域([管理網站與環境](https://wpengine.com/support/environments/))。請在網域設定頁面新增以下內容:

- Production 環境的自訂網域,例如 `example.com` 和 `www.example.com`。
- 外掛已啟用的每個 staging 或 development 環境的 `environmentname.wpenginepowered.com` 網域。
- Production 環境的 `environmentname.wpenginepowered.com` 網域(如果在自訂網域指向該網站之前,網站是透過該網域開啟的)。

#### 複製環境

在 User Portal 中使用 `Push to` 或 `Pull from` 建立的副本,當您選擇 `Full`,或選擇 `Custom` 並勾選資料庫資料表時,會包含資料庫([複製環境](https://wpengine.com/support/copy-site/))。資料庫包含 FastComments 外掛的設定,以及將外掛連結到您 FastComments 帳戶的權杖。從 production 複製出來的 staging 環境會載入與 production 相同的留言串,因為外掛是以 WordPress 文章 ID 來識別每個留言串。

從 3.20.0 版本開始,外掛會偵測到網站執行的位址與其原本連結時的位址不同。它會停止在該環境中同步留言與使用者,並在 WordPress 管理後台顯示一個通知,提供三個選項:

- `This is a copy`:在該環境中同步保持關閉,留言為唯讀。請將此選項用於 staging 和 development 環境。
- `The site moved`:連結會移轉到此位址,並在此恢復同步。舊位址的網站會停止同步。
- `This is a new site`:網站會與 FastComments 中斷連結,並重新開始設定。WordPress 中的留言會保留。

在管理員做出選擇之前,副本的訪客仍然可以發表留言,而這些留言會顯示在 production 網站上。例外情況是 WordPress 回報的環境類型不是 `production` 的環境。在做出選擇之前,該環境的留言為唯讀。在第一次將 production 複製到某個環境後,請選擇 `This is a copy`。

在外掛已連結之後,將 production 環境的 WordPress 位址從其 `environmentname.wpenginepowered.com` 網域更改為自訂網域,也屬於位址變更。在此期間,production 環境的留言仍可正常運作。請選擇 `The site moved` 以恢復同步。

若要讓某個環境無論其位址為何都保持暫停狀態,請在其 `wp-config.php` 中加入 `define('FASTCOMMENTS_SAFE_MODE', true);`。在移除該行之前,同步會保持關閉,留言為唯讀。

WP Engine 的設定(例如快取排除項目)不會在環境之間複製。請分別檢查每個環境的 `Alternate cron` 開關。