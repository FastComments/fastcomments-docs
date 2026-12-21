[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 端點提供建立留言的功能。

常見的使用情境包括自訂 UI、整合或匯入。

注意事項：

- 此 API 可在需要時「即時」更新留言小工具（這會將 `creditsCost` 從 `1` 增加到 `2`）。
- 若有提供電子郵件，此 API 會自動在我們的系統中建立使用者物件。
- 嘗試儲存兩則電子郵件不同但使用者名稱相同的留言時，第二則留言將會產生錯誤。
- 如果您指定了 `parentId`，且子留言的 `notificationSentForParent` 為 false，**我們將會為父留言發送通知**。此操作每小時執行一次（我們會將通知批次處理，以減少發送的電子郵件數量）。
- 如果您想在建立使用者時發送歡迎郵件，或發送留言驗證郵件，請在查詢參數中將 `sendEmails` 設為 `true`。
- 透過此 API 建立的留言會顯示在管理應用程式的 Analytics 與 Moderation 頁面中。
- 若該設定已開啟，「bad words」仍會在留言者名稱與留言文字中被遮蔽。
- 透過此 API 建立的留言在需要時仍可進行垃圾訊息檢查。
- 例如最大留言長度等設定，若是透過 Customization Rule 管理頁面設定的，也會在此處套用。

要在留言小工具中顯示所需提交的最少資料如下：

[inline-code-attrs-start title = '最少留言 POST cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

一個更貼近實際的請求可能如下：

[inline-code-attrs-start title = '留言 POST cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = '留言 POST 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** 該留言是否應對正在檢視具有相同 urlId 之留言小工具實例的使用者「即時」顯示。注意：點數成本會從 1 增加到 2。 **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = '留言 POST 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** 失敗時包含此欄位。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** 失敗時包含此欄位。 **/
    reason?: string
    /** 已建立的留言。 **/
    comment?: Comment
    /** 相關聯的使用者，可能已存在，也可能尚未存在。 **/
    user?: User
}
[inline-code-end]