#### 更新

外掛程式的更新方式是在儲存庫中替換其目錄。在一個新的分支中：

[inline-code-attrs-start title = '更新 FastComments 外掛程式'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

推送該分支並如同首次安裝時一樣開啟 pull request。外掛程式會在部署後的第一個 WordPress 請求時偵測到新版本，並在需要時更新其資料庫資料表。與 FastComments 的連線以及外掛程式設定都會保留。

VIP Dashboard 的 `Plugins` 面板會列出已部署外掛程式的可用更新（[Codebase Manager](https://docs.wpvip.com/codebase-manager/)）。

#### 移除

停用外掛程式會從 WordPress 資料庫中移除連線權杖，並取消排程同步事件。此程式碼僅在於 `Plugins` 畫面上停用外掛程式時執行。從 `plugin-loader.php` 中移除該行並不會執行它，權杖與排程事件仍會保留在資料庫中。

若要移除一個以程式碼啟用的外掛程式：

1. 從 `/client-mu-plugins/plugin-loader.php` 中移除 `wpcom_vip_load_plugin()` 行並部署。保留 `plugins/fastcomments` 目錄。
2. 在 `Plugins` 畫面上，如果外掛程式處於未啟用狀態，請在 FastComments 下方點擊 `Activate`，然後點擊 `Deactivate`。
3. 從儲存庫中刪除 `plugins/fastcomments` 目錄並部署。

已同步至 WordPress 的留言會保留在 WordPress 資料庫中，佈景主題的留言區會再次顯示。您 FastComments 帳戶中的留言不會被刪除。若要先將最近的留言複製到 WordPress，請在移除外掛程式前執行 `Manually Sync`。