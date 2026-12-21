[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由用于通过 id 删除单个 SSO 用户。

请注意，使用该用户的负载重新加载评论组件时，将无缝地重新创建该用户。

可以通过 `deleteComments` 查询参数删除该用户的评论。请注意，如果此参数为 true：

1. 该用户的所有评论将被实时删除。
2. 所有__子级__（现在成为孤儿的）评论将根据每个评论所关联页面的配置被删除或匿名化。例如，如果线程删除模式为“匿名化”，则回复将保留，该用户的评论将被匿名化。这仅在 `commentDeleteMode` 为 `Remove`（默认值）时适用。
3. `creditsCost` 变为 `2`。

### 匿名化的评论

您可以通过设置 `commentDeleteMode=1` 来保留该用户的评论，但将其匿名化。

如果该用户的评论被匿名化，则以下值将被设置为 null：

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` 和 `isDeletedUser` 将被设置为 `true`。

在渲染时，评论组件将使用 `DELETED_USER_PLACEHOLDER`（默认值："[deleted]"）作为该用户的名称，并使用 `DELETED_CONTENT_PLACEHOLDER` 作为评论内容。这些可以通过组件自定义界面进行自定义。

### 示例

[inline-code-attrs-start title = 'SSOUser 删除 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 删除请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // 默认值
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** 您可以将其设置为 true 以同时删除该用户的评论。这将使积分消耗翻倍。 **/
    deleteComments?: 'true' | 'false'
    /** 您可以根据需要设置此项，以决定如何处理该用户的评论。 **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 删除响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** 失败时包含。 **/
    reason?: string
    user?: SSOUser; // 成功时我们返回被删除的用户。
}
[inline-code-end]