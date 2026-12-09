該小工具會將請求傳送至 FastComments 伺服器，因此留言活動不會出現在 Pagely 網站的流量統計或存取記錄中。這些活動會記錄在您的 FastComments 帳戶中。

#### 衡量留言活動

[Analytics 頁面](https://fastcomments.com/auth/my-account/analytics) 會為該帳戶報告以下內容：

- `Users Online`：目前正在檢視包含該小工具之頁面的訪客數量。此數值為即時資料。
- `Top Pages`：留言最多的頁面。`Sort by users online` 則會改為依目前訪客數排序清單。
- `Page Loads`：包含該小工具的頁面每日被開啟的次數。
- `Comments Left`：每日發布的所有留言，包括未核准的留言與垃圾留言。
- `Votes Left`：每日對留言的投票。
- `Accounts Created`：首次在網站上留言的留言者，以及新的 SSO 使用者，按日統計。

每日指標最多延遲一分鐘。請參閱 [Site Analytics](/guide-analytics.html#analytics-site)。

將 `Comments Left` 與 `Page Loads` 進行比較，可以得出文章瀏覽中有多少比例產生了留言。

發送給管理員與版主的摘要電子郵件也包含該期間的新留言數、已核准留言數、垃圾留言數以及新使用者數。

#### 在網站上顯示活動

此外掛會將文章清單中每篇文章旁顯示的 WordPress 留言數替換為來自 FastComments 的留言數。這些數字會在頁面載入後以每頁一個請求的方式載入，因此快取的彙整頁面也能顯示最新的數字。

三個小工具會列出整個網站的活動。每個小工具都可以透過短代碼使用，也可以在 `Appearance > Widgets` 下作為小工具使用：

- `[fastcomments_recent_comments]` 列出最新的留言。請參閱 [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget)。
- `[fastcomments_recent_discussions]` 列出有最新留言活動的文章。請參閱 [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget)。
- `[fastcomments_top_pages]` 列出留言最多的文章。請參閱 [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget)。

這些小工具會在瀏覽器中載入其內容，因此在由 Pagely 頁面快取提供的頁面上也能顯示即時資料。

#### 讓留言者回訪

當有人回覆留言者的留言或提及他們時，FastComments 會透過電子郵件通知留言者。留言者也可以訂閱文章，並選擇立即接收新留言、以每小時摘要或每日摘要的方式接收。已登入的留言者可以在小工具中的鈴鐺圖示下查看通知。請參閱 [Notifications](/guide-notifications.html)。

通知電子郵件由 FastComments 發送，不會使用 WordPress 網站的電子郵件設定。

對於已開啟該文章的訪客，新留言、投票與回覆會即時顯示，無需重新載入頁面。

#### 減少留言步驟

當外掛的 SSO 選項啟用時，已登入 WordPress 的訪客可以使用其 WordPress 帳戶留言，而無需另外建立帳戶。SSO 可在 FastComments 外掛頁面的 `SSO Settings` 下啟用。請參閱 [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) 以及本指南 Page Cache 章節中關於已登入使用者的說明。

#### 投票

在小工具自訂設定中開啟 `Enable Polls` 後，留言工具列會新增一個投票按鈕。投票結果會對所有正在檢視該文章的人即時更新。請參閱 [Polls 文件](/guide-polls.html)。