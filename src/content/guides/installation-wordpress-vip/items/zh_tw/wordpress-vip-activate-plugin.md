WordPress VIP 建議以程式碼方式啟用外掛。未以程式碼啟用的外掛，可以在 WordPress 管理後台的 `Plugins` 頁面啟用。

#### 以程式碼啟用

將以下一行加入 `/client-mu-plugins/plugin-loader.php`，並在與外掛相同的分支上提交：

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

必須提供主檔案的路徑。`wpcom_vip_load_plugin( 'fastcomments' )` 會尋找 `fastcomments/fastcomments.php` 或 `fastcomments/plugin.php`，而此外掛並沒有這兩個檔案。

部署完成後，`Plugins` 頁面會顯示 FastComments 已透過程式碼啟用，且不會有 `Activate` 與 `Deactivate` 連結。

以程式碼啟用的外掛不會執行啟用掛鉤（[Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)）。FastComments 外掛並不依賴其啟用掛鉤。它會在載入後的第一個 WordPress 請求時建立資料庫資料表並排程同步事件，因此不需要先在 `Plugins` 頁面啟用。

#### 在 Plugins 頁面啟用

若沒有在 `plugin-loader.php` 中加入該行程式碼，請前往每個環境的 WordPress 管理後台中的 `Plugins` 頁面，並在 FastComments 下方點擊 `Activate`。此啟用狀態會儲存在該環境的資料庫中，因此從其他環境進行的資料同步會覆寫它。

#### 多站網路

以 `wpcom_vip_load_plugin()` 載入的外掛會在多站網路中的每個網站上啟用。每個網站會分別連線至 FastComments，且在管理員於該網站開啟 FastComments 設定之前，該網站不會與 FastComments 通訊。未連線的網站會繼續使用 WordPress 的留言系統。

若只想在特定網站上載入外掛，請檢查網站 ID：

[inline-code-attrs-start title = '在選定的網路網站上載入外掛'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]