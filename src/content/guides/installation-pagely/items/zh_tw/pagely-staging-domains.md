FastComments 小工具只會載入於您帳戶[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中列出的網域。請新增網站開啟時使用的每個網域,包括正式環境、測試環境(staging)與預覽主機名稱。

#### 預覽網址

沒有主要網域的應用程式在預覽模式下會以 `*.pressdns.com` 子網域提供服務,且所有快取在預覽網址上皆已停用([瞭解預覽模式](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode))。若要在預覽網址上測試 FastComments,請在網域設定頁面新增該主機名稱。

#### 測試網站(Staging Sites)

Pagely 測試網站是一個擁有自己主要網域的獨立應用程式,通常是類似 `staging.example.com` 的子網域([建立測試環境](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment))。請在網域設定頁面新增測試網域。

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) 會同時複製檔案與資料庫,因此從正式環境複製而來的測試網站會保留 FastComments 外掛的設定。由於外掛是透過 WordPress 文章 ID 來識別每個討論串,測試網站會使用相同的 FastComments 帳戶,並載入與正式環境相同的留言討論串。在測試網站上發佈的留言會出現在正式網站上。測試完成後,請從 FastComments 審核頁面移除測試留言。

複製的資料庫也包含將外掛連結至 FastComments 的權杖(token),因此測試網站會使用相同帳戶執行自己的留言同步作業。當測試網站不在測試時,請停用該外掛。停用外掛會從測試網站的資料庫中移除權杖,並停止該處的同步作業,且不會影響正式網站。

#### 網域別名

如果網站會回應在 Atomic 中該應用程式 `Domains` 分頁下新增的其他網域([在 Atomic 中新增網域別名](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)),例如 `www.example.com`,請同樣在網域設定頁面新增每個別名。