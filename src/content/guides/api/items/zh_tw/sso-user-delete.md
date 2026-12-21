[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由可透過 id 刪除單一 SSO 使用者。

請注意，若再次以該使用者的 payload 載入留言小工具，將會無縫地重新建立該使用者。

可以透過 `deleteComments` 查詢參數來刪除該使用者的留言。請注意，若此參數為 true：

1. 該使用者的所有留言將會即時刪除。
2. 所有 __子__（現為孤兒）留言將根據每則留言所屬頁面的設定被刪除或匿名化。例如，若討論串刪除模式為「anonymize」，則回覆將保留，而該使用者的留言將被匿名化。此設定僅在 `commentDeleteMode` 為 `Remove`（預設值）時適用。
3. `creditsCost` 將變為 `2`。

### 匿名化的留言

您可以保留該使用者的留言，但透過設定 `commentDeleteMode=1` 將其匿名化。

若該使用者的留言被匿名化，則以下值將被設為 null：

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` 與 `isDeletedUser` 將被設為 `true`。

在渲染時，留言小工具將使用 `DELETED_USER_PLACEHOLDER`（預設：「[deleted]」）作為該使用者的名稱，並使用 `DELETED_CONTENT_PLACEHOLDER` 作為留言內容。這些可透過 Widget Customization UI 自訂。

### 範例

[inline-code-attrs-start title = 'SSOUser 刪除 cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 刪除請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 刪除回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]