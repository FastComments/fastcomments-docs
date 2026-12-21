[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

投票必须通过 `urlId` 来获取。

费用基于返回的投票数量，每返回 `1000` 条投票收取 `1 credit`，最低收费为 `1`。

### 投票类型

共有三种类型的投票：

- 已认证投票（Authenticated Votes），已应用到对应的评论。你可以通过此 API 创建这类投票。
- 已认证投票，但**待**验证，因此尚未应用到评论。这类投票在用户使用 FastComments.com 的*登录以投票*机制时创建。
- 匿名投票（Anonymous Votes），已应用到对应的评论。这类投票随匿名评论一起创建。

为了减少混淆，这些投票在 API 中以单独的列表返回。

[inline-code-attrs-start title = 'Votes cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Votes 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Votes 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** 失败时包含。 **/
    reason?: string
    /** 已授权、已验证并应用到对应评论的投票。 **/
    appliedAuthorizedVotes: Vote[]
    /** 已应用到对应评论的匿名投票。 **/
    appliedAnonymousVotes: Vote[]
    /** 待验证、尚未应用到对应评论的投票。 **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### 匿名投票说明

请注意，通过此 API 创建的匿名投票会出现在 `appliedAuthorizedVotes` 列表中。由于它们是通过带有 API 密钥的 API 创建的，因此被视为已授权。

`appliedAnonymousVotes` 结构用于在没有电子邮件、API 密钥等情况下创建的投票。