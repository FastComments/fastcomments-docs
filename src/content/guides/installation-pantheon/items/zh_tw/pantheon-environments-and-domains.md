#### 平台網域

每個 Pantheon 環境都透過一個平台網域提供服務：

- 開發：`dev-<site>.pantheonsite.io`
- 測試：`test-<site>.pantheonsite.io`
- 正式：`live-<site>.pantheonsite.io`
- Multidev：`<env>-<site>.pantheonsite.io`

FastComments 只會載入列於您帳戶[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中的網域。請新增正式網站的自訂網域，以及每個您在啟用 FastComments 的情況下檢視網站的平台網域。

#### 環境之間的程式碼與內容

程式碼透過部署從開發環境往上推送到測試環境再到正式環境。內容則往下流動：每個環境都有自己的資料庫與檔案，而測試與開發環境可以使用正式環境資料庫的副本進行重新整理。因此，FastComments 外掛或模組必須在每個環境上分別啟用，且其設定會依環境分別儲存。

當測試或開發環境收到正式環境資料庫的副本時，該副本包含在正式環境上儲存的 FastComments 設定。

#### 開發與測試環境上的留言串

頁面的留言串是透過內容 ID 來識別，而非透過網域。WordPress 外掛使用文章 ID，而 Drupal 模組使用 `drupal-<entity type>-<entity ID>`，除非該欄位設定了自訂識別碼。當開發或測試環境擁有正式環境資料庫的副本並使用相同的 FastComments 帳戶時，開發或測試環境上的文章會顯示與正式環境相同的留言串，且在該處發布的留言也會出現在正式環境上。請在 FastComments 審核儀表板中刪除測試留言。

在 WordPress 上，複製的資料庫也包含將外掛連接到 FastComments 的權杖，因此開發或測試網站會使用相同的帳戶執行自己的留言同步。當沒有在測試時，請在開發與測試環境上停用外掛。停用它會將權杖從該環境的資料庫中移除，並停止該處的同步。這不會影響正式環境。

#### 休眠的環境

Pantheon Cron 不會在閒置且已停止運作的環境上執行。在 WordPress 上，當環境已停止運作時，外掛的同步不會在該環境上執行。小工具不依賴 cron。