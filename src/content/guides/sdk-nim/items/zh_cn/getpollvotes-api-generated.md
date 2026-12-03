单个投票背后的各项投票记录，按时间从旧到新排列。

投票属于某条评论，因此投票记录总是按单个投票读取 - 必须提供 commentId。这确保每个查询都能利用集合已有的索引。

遵循投票的隐私设置：匿名投票的投票记录无法读取（poll-anonymous），无论是通过此接口还是通过 id。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| options | GetPollVotesOptions | 否 |  |

## 响应

返回：[`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## 示例

[inline-code-attrs-start title = 'getPollVotes 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVotes(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotesOptions()
)

if response.isSome:
  let pollVotes = response.get()
  echo "Found ", pollVotes.votes.len, " votes"
else:
  echo "Failed to fetch poll votes: ", httpResponse.status
[inline-code-end]