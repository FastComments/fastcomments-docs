[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 端點提供更新單一留言的功能。

注意事項：

- 此 API 可在需要時「即時」更新留言小工具（這會將基礎 `creditsCost` 從 `1` 增加到 `2`）。
  - 這可以讓留言在不同頁面之間「即時」遷移（變更 `urlId`）。
  - 遷移會額外花費 `2` 點數，因為頁面會被預先計算，這是 CPU 密集的操作。
- 與建立 API 不同，此 API 不會在提供電子郵件時自動在我們的系統中建立使用者物件。
- 透過此 API 更新的留言仍可在需要時進行垃圾訊息檢查。
- 若透過自訂規則管理頁面設定了相關配置（例如最大留言長度），也會在此處套用。
- 若要允許使用者更新其留言文字，您只需在請求主體中指定 `comment`。我們會自動產生對應的 `commentHTML`。
  - 如果您同時定義了 `comment` 和 `commentHTML`，我們將不會自動產生 HTML。
  - 如果使用者在新文字中加入了提及或主題標籤，仍會像 `POST` API 一樣被處理。
- 在更新留言的 `commenterEmail` 時，最好同時指定 `userId`。否則，您必須確保擁有此電子郵件的使用者屬於您的租戶，否則請求將會失敗。
- 如果目標留言已被鎖定（`isLocked: true`），請求將被拒絕並回傳 `code: 'locked'`。請先解鎖留言、進行更新，然後視需要重新鎖定。


[inline-code-attrs-start title = '最小留言 PATCH cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = '留言 PATCH 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** 執行更新的使用者。如有需要，可用於檢查其是否有權編輯該留言。  **/
    contextUserId?: string
	/** 是否應檢查新留言是否類似垃圾訊息？  **/
    doSpamCheck?: 'true' | 'false'
	/** 留言是否應對正在檢視具有相同 urlId 的留言小工具實例的使用者「即時」顯示。注意：點數成本會從 1 增加到 2。 **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = '留言 PATCH 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** 失敗時包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** 失敗時包含。 **/
    reason?: string
}
[inline-code-end]