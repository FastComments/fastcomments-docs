[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 端點提供刪除留言的功能。

注意事項：

- 此 API 可在需要時「即時」更新留言小工具（這會將 `creditsCost` 從 `1` 增加到 `2`）。
- 此 API 會刪除所有子留言。
- 如果目標留言已被鎖定（`isLocked: true`），請求將被拒絕並回傳 `code: 'locked'`。請先解鎖留言，再進行刪除。

[inline-code-attrs-start title = 'Comment DELETE cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Comment DELETE 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** 執行更新的使用者。如有需要，可用於檢查該使用者是否有權刪除留言。 **/
    contextUserId?: string
	/** 是否應向正在檢視具有相同 urlId 之留言小工具的使用者「即時」刪除留言。注意：點數成本會從 1 增加到 2。 **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Comment DELETE 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** 失敗時包含此欄位。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** 失敗時包含此欄位。 **/
    reason?: string
}
[inline-code-end]