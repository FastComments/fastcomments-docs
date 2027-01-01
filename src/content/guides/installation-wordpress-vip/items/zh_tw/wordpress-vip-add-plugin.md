在 WordPress VIP 上，無法從 WordPress 管理後台安裝、更新或刪除外掛。外掛是透過將其檔案提交至應用程式的 wpcomvip GitHub 儲存庫中的 `/plugins` 目錄來新增的（[Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)）。WordPress VIP 要求每個外掛使用獨立的 pull request。

每個環境都從儲存庫的一個分支進行部署。該分支會顯示在 VIP Dashboard 中所選環境的 `Code > Repository Management` 下方。在以下指令中，請將 `<repository>` 替換為儲存庫名稱，並將 `<non-production-branch>` 替換為部署到非正式環境的分支：

[inline-code-attrs-start title = '新增 FastComments 外掛'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

該壓縮檔是來自 [wordpress.org](https://wordpress.org/plugins/fastcomments/) 的最新版本。它會解壓縮至 `plugins/fastcomments`，外掛的主檔案為 `plugins/fastcomments/fastcomments-wordpress-plugin.php`。

從 `add/fastcomments` 對非正式環境分支開啟一個 pull request。合併後即會將程式碼部署至該環境。測試完成後，再從 `add/fastcomments` 對部署到正式環境的分支開啟第二個 pull request。

這些步驟適用於使用 Default Deployment 的環境。使用 Custom Deployment 的環境會從另一個儲存庫部署程式碼。在這種情況下，請將外掛新增至該儲存庫的 `/plugins` 目錄。

#### 檔案系統

WordPress VIP 上的應用程式容器是唯讀的，因此會將檔案寫入本機檔案系統的外掛在未經修改的情況下無法運作（[Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)）。FastComments 外掛不會寫入檔案。它將其設定儲存為 WordPress 選項，並將同步狀態儲存在兩個資料庫資料表 `fastcomments_comment_ids` 和 `fastcomments_event_ids` 中（使用網站的資料表前綴）。

#### 對外請求

外掛與 FastComments 之間的所有通訊，都是透過 WordPress HTTP API 從 WordPress 伺服器對 `fastcomments.com`（EU 帳戶則為 `eu.fastcomments.com`）發出的對外 HTTPS 請求。FastComments 不會對網站開啟對內連線。

外掛會在設定過程中、同步執行時、管理員使用外掛的同步與 SSO 設定時，以及在啟用 SSO 的情況下建立或修改 WordPress 使用者時，發送這些請求。在渲染文章時，外掛不會向 FastComments 發送請求。留言是由訪客的瀏覽器載入的。