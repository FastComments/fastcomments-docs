1. 在 WP Engine 環境的 WordPress 管理後台中，前往 `Plugins > Add Plugin`，搜尋 `FastComments`，然後安裝並啟用該外掛。
2. 在管理選單中點擊 `FastComments` 並完成設定。
3. 在[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中新增網站的網域，以及您用於測試的任何環境的 `environmentname.wpenginepowered.com` 網域。
4. 在 WordPress 管理後台中，透過 `WP Engine > Caching > Clear All Caches` 清除頁面快取，讓快取的頁面載入留言小工具。
5. 在[留言審核設定](https://fastcomments.com/auth/my-account/moderate-comments/settings)頁面中選擇留言的核准方式以及垃圾留言的處理方式。
6. 在[留言審核員](https://fastcomments.com/auth/my-account/moderate-comments/moderators)頁面中新增負責審核留言的人員。
7. 在 WP Engine 使用者入口網站中，於環境的 `Utilities` 頁面開啟 `Alternate cron`，讓留言同步依排程執行。