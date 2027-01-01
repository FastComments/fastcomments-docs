請在正式環境上執行設定，因為其資料庫包含網站目前的留言。

在 WordPress 管理後台中，點選選單中的 `FastComments`。設定需要具有 `manage_options` 權限的使用者，例如管理員。它會詢問您的帳號是否位於歐盟、將網站連結至 FastComments 帳號，並可上傳網站現有的 WordPress 留言。請保持設定頁面開啟，直到上傳完成。每個設定步驟都在 [WordPress 指南](/guide-installation-wordpress.html) 中有說明。

如果網站尚未上線，請在執行設定之前，將其自訂網域設為主要網域。外掛會在連線時記錄網站的位址，之後若變更位址，同步將會暫停，直到管理員確認為止。請參閱 [環境與資料同步](#wordpress-vip-environments)。

#### 原生 WordPress 留言

設定完成後，FastComments 小工具會取代佈景主題的留言區塊顯示。對 `wp-comments-post.php` 的請求以及透過 WordPress REST API 建立留言的操作，都會以 `403` 回應拒絕。留言會在 FastComments 中進行審核，且 WordPress 管理選單中的 `Comments` 項目會被 `FastComments` 取代。

會過濾原生 WordPress 留言表單的垃圾訊息外掛（例如 Akismet）不會檢查透過 FastComments 發佈的留言。FastComments 有自己的 [垃圾訊息偵測](/guide-moderation.html#spam-detection)。

在 WordPress 中關閉 `Allow comments` 的文章，如果佈景主題為該文章輸出其留言範本，則會將其現有留言顯示為唯讀。