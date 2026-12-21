[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

此路由提供透過 id 刪除 `TenantUser` 的功能。

可以透過 `deleteComments` 查詢參數刪除該使用者的留言。請注意，如果此參數為 true：

1. 該使用者的所有留言將會即時刪除。
2. 所有__子__留言（現在成為孤兒的留言）將根據每則留言所關聯的頁面設定被刪除或匿名化。例如，如果討論串刪除模式為「anonymize」，則回覆將保留，且該使用者的留言將被匿名化。這僅在 `commentDeleteMode` 為 `Remove`（預設值）時適用。
3. `creditsCost` 變為 `10`。

### 匿名化的留言

您可以保留該使用者的留言，但只需透過設定 `commentDeleteMode=1` 將其匿名化。

如果該使用者的留言被匿名化，則以下值將被設為 null：

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` 和 `isDeletedUser` 將被設為 `true`。

在渲染時，留言小工具將使用 `DELETED_USER_PLACEHOLDER`（預設值：「[deleted]」）作為該使用者的名稱，並使用 `DELETED_CONTENT_PLACEHOLDER` 作為留言內容。這些可以透過 Widget Customization UI 進行自訂。

### 範例

[inline-code-attrs-start title = 'TenantUser 刪除 cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 刪除請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 刪除回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]