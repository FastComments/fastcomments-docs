FastComments 小工具只會在您帳戶的[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中所列出的網域上載入。請新增網站開啟時使用的每個網域,包括正式環境、測試環境(staging)與預覽主機名稱。

#### 預覽網址

沒有主要網域的應用程式在預覽模式下會透過 `*.pressdns.com` 子網域提供服務,且所有快取在預覽網址上都會停用([瞭解預覽模式](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode))。若要在預覽網址上測試 FastComments,請在網域設定頁面新增該主機名稱。

#### 測試環境網站

Pagely 測試環境網站是一個獨立的應用程式,擁有自己的主要網域,通常是諸如 `staging.example.com` 的子網域([建立測試環境](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment))。請在網域設定頁面新增測試環境網域。

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) 會同時複製檔案與資料庫,因此從正式環境複製出來的測試環境網站會保留 FastComments 外掛設定,以及將外掛連結到您 FastComments 帳戶的權杖(token)。測試環境網站會載入與正式環境相同的留言串,因為外掛是透過 WordPress 文章 ID 來識別每個留言串。

自 3.20.0 版起,外掛會偵測到網站執行的位址與其原本連結時的位址不同。此時外掛會停止在該網站上同步留言與使用者,並在 WordPress 管理介面中顯示一個通知,提供三個選項:

- `This is a copy`(這是一份複本):同步保持關閉,且此網站上的留言為唯讀。測試環境網站請使用此選項。
- `The site moved`(網站已搬遷):連結會移至此位址,並在此恢復同步。舊位址上的網站將停止同步。
- `This is a new site`(這是一個新網站):網站會與 FastComments 中斷連結,並重新開始設定。WordPress 中的留言會保留。

在管理員做出選擇之前,測試環境網站的訪客仍可發表留言,而這些留言會出現在正式環境網站上。例外情況是 WordPress 回報的環境類型不是 `production` 的網站。在做出選擇之前,該網站上的留言為唯讀。每次複製到新的測試環境位址後,請選擇 `This is a copy`。

若要讓網站無論位址為何都保持暫停狀態,請在其 `wp-config.php` 中加入 `define('FASTCOMMENTS_SAFE_MODE', true);`。在移除該行之前,同步會保持關閉,且留言為唯讀。

#### 網域別名

如果網站會回應在 Atomic 中該應用程式 `Domains` 分頁下新增的其他網域([在 Atomic 中新增網域別名](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)),例如 `www.example.com`,請同樣在網域設定頁面新增每個別名。