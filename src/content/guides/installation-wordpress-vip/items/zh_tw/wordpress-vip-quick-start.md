1. 將 FastComments 外掛新增至應用程式的 wpcomvip GitHub 儲存庫中的 `/plugins` 目錄，如 [Add the Plugin to the Repository](#wordpress-vip-add-plugin) 中所述。
2. 透過在 `/client-mu-plugins/plugin-loader.php` 中加入 `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` 來啟用它。
3. 為了避免正式環境資料庫的副本發佈到正式環境的留言討論串，請在 `/vip-config/vip-config.php` 中為非正式環境定義 `FASTCOMMENTS_SAFE_MODE`，如 [Environments and Data Sync](#wordpress-vip-environments) 中所述。
4. 將變更合併到部署至非正式環境的分支，進行測試，然後再合併到部署至正式環境的分支。
5. 在正式環境的 WordPress 管理後台中，點擊選單中的 `FastComments` 並完成設定。
6. 在[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)上新增該網站的網域。
7. 清除應立即顯示新留言區塊的文章的頁面快取。其他頁面會在其快取項目過期時更新，預設為 30 分鐘後。