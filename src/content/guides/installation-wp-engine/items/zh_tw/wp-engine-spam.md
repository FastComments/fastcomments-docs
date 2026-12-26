FastComments 設定完成後,留言便不再提交至 WordPress。小工具會將訪客瀏覽器中的每則留言傳送至 FastComments,並在顯示前進行垃圾訊息檢查。

#### WordPress 原生留言端點

外掛會封鎖兩種向 WordPress 提交留言的原生方式。對 `wp-comments-post.php` 的請求,以及透過 WordPress REST API 建立留言的請求,都會以 `403` 回應拒絕。直接向這些端點發文的機器人不再會在 `wp_comments` 資料表中新增資料列。

會過濾 WordPress 原生留言表單的垃圾訊息外掛(例如 Akismet)不會檢查透過 FastComments 發布的留言。垃圾訊息過濾改由 FastComments 處理。

#### 從 WordPress 匯入的留言

設定過程中的匯入會保留每則留言在 WordPress 中的狀態:

- 在 WordPress 中被標記為垃圾訊息的留言會以垃圾訊息狀態匯入,並保持隱藏。
- 待審核的留言會以未核准狀態匯入,並保持隱藏。
- 在垃圾桶中的留言不會被匯入。

#### 垃圾訊息偵測

垃圾訊息偵測預設為啟用,並在留言發布時執行。被偵測為垃圾訊息的留言會保持隱藏,直到版主將其標記為 `Not Spam`。管理員與版主的留言不會被檢查。

偵測器會從審核中學習。將留言標記為 `Spam`,或將被偵測出的留言標記為 `Not Spam`,都會訓練偵測器。`Spam Filter` 設定可選擇使用哪種偵測器:

- `Naïve Bayes (Shared)`:由所有 FastComments 帳戶共同訓練的分類器。
- `Naïve Bayes (Isolated)`:僅由您帳戶中的審核動作訓練的分類器。
- `LLM`:大型語言模型。此選項在 Flex 方案中可用(按使用的 token 計費),在 Unlimited 方案中則為內含。

FastComments 也會為網站上的每位留言者維護一個信任係數,依據的因素包括留言時間長短、留言數量,以及留言是否曾被置頂。對於信任係數高的留言者,垃圾訊息過濾器會較為寬鬆。

偵測器與信任係數的說明請見 [Spam Detection](/guide-moderation.html#spam-detection)。

#### 高垃圾訊息量時的設定

以下設定位於 [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) 頁面:

- `Block Spam` 會拒絕看似垃圾訊息的留言,並要求留言者修改。該留言不會被儲存,也不會進入審核佇列。
- `How to Handle Repeat Comments` 可允許重複留言、封鎖它們,或將其標記為垃圾訊息並留待審核。
- `Only Auto Approve Verified Comments` 會隱藏尚未驗證電子郵件地址的留言者所發的留言,直到版主核准為止。
- `Automatically Remove Unverified Comments` 會刪除在您選擇的期限後仍未驗證的留言。經版主核准的未驗證留言會被保留。
- `Automatically Send Profane Comments to Spam` 會隱藏符合黑名單字詞的留言並將其標記為垃圾訊息,而非遮蔽符合的字詞。

#### 垃圾訊息與頁面快取

留言由小工具在瀏覽器中載入,並不屬於 WP Engine 快取的 HTML 的一部分。被標記為垃圾訊息或被移除的留言會從頁面上消失,無需清除快取。