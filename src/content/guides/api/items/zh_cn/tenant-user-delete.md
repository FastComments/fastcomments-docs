[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

此路由提供通过 id 删除 `TenantUser` 的功能。

可以通过 `deleteComments` 查询参数删除该用户的评论。请注意，如果将其设置为 true：

1. 该用户的所有评论将被实时删除。
2. 所有__子级__（现已孤立）评论将根据每条评论关联页面的配置被删除或匿名化。例如，如果线程删除模式为“匿名化”，则回复将保留，该用户的评论将被匿名化。这仅在 `commentDeleteMode` 为 `Remove`（默认值）时适用。
3. `creditsCost` 将变为 `10`。

### 匿名化的评论

您可以通过设置 `commentDeleteMode=1` 来保留用户的评论，但将其匿名化。

如果用户的评论被匿名化，则以下值将被设置为 null：

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` 和 `isDeletedUser` 将被设置为 `true`。

在渲染时，评论组件将使用 `DELETED_USER_PLACEHOLDER`（默认值：“[deleted]”）作为用户名，并使用 `DELETED_CONTENT_PLACEHOLDER` 作为评论内容。这些可以通过 Widget Customization UI 进行自定义。

### 示例

[inline-code-attrs-start title = 'TenantUser 删除 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 删除请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // 默认值
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** 您可以将其设置为 true 以同时删除该用户的评论。这将使积分消耗翻倍。 **/
    deleteComments?: 'true' | 'false'
    /** 您可以根据需要设置此项，以决定如何处理该用户的评论。 **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 删除响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** 失败时包含。 **/
    reason?: string
}
[inline-code-end]