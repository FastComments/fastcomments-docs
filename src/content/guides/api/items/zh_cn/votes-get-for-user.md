[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

允许获取用户在给定 `urlId` 上留下的投票。需要传入一个 `userId`，可以是任何 FastComments.com 用户或 `SSO User`。

费用基于返回的投票数量，每返回 `1000` 条投票消耗 `1 credit`，最低收费为 `1`。

如果您想显示用户是否已对某条评论投票，此接口非常有用。在获取评论时，只需同时为使用相同 `urlId` 的用户调用此 API 即可。

如果您使用的是匿名投票，则应改为传入 `anonUserId`。

[inline-code-attrs-start title = '获取用户投票的 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = '获取匿名用户投票的 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

请注意，匿名投票会出现在 `appliedAuthorizedVotes` 列表中。由于它们是通过 API 使用 API 密钥创建的，因此被视为已授权。

[inline-code-attrs-start title = '获取用户投票的请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = '获取用户投票的响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** 失败时包含。 **/
    reason?: string
    /** 已授权、已验证并应用到对应评论的投票。 **/
    appliedAuthorizedVotes: Vote[]
    /** 等待验证、尚未应用到对应评论的投票。 **/
    pendingVotes: Vote[]
}
[inline-code-end]