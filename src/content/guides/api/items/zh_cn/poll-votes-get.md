[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

列出某个投票计数背后的所有个人投票，按时间从旧到新排序。每返回 100 条投票消耗 1 个积分。

投票属于某条评论，因此每次只能读取一个投票的数据，且必须提供 `commentId`。可以使用 `voterId` 进一步缩小范围以查看某人的投票方式，或使用 `optionId` 列出选择了某个选项的所有人。

每次调用最多返回 1000 条投票。使用 `skip` 可分页获取更多数据。

投票的 `privacy` 设置会被遵守：匿名投票的投票记录无法读取，请求会失败并返回 `poll-anonymous`。详情请参阅 `PollVote` 结构。

[inline-code-attrs-start title = 'PollVotes Get cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### 统计每个选项的投票数

您无需手动累加这些数据来获取结果——投票本身就带有自己的计数。请改用 `GET /api/v1/polls/:commentId` 读取投票数据，当您需要知道谁投了票时再使用此 API。

### 页面上的所有投票

没有页面级别的投票列表功能。要报告整个页面的情况，请先使用 `GET /api/v1/comments` 获取该页面的评论（它会返回每条评论的投票及其计数），然后再读取您关注的投票的投票记录。