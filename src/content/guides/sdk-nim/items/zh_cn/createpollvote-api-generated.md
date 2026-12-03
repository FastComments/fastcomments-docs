在投票中记录一次投票，或将已有投票移动到不同选项。每位投票者在每个投票中最多只有一票，因此对同一投票者再次调用此接口会移动其投票，而不是新增一票。

此接口遵循站点的投票设置：如果投票设置为仅限登录用户，则仅使用 anonUserId 的投票会被拒绝，并且匿名投票会按 IP 按投票进行速率限制。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createPollVoteBody | CreatePollVoteBody | 否 |  |

## 响应

返回：[`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## 示例

[inline-code-attrs-start title = 'createPollVote 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "投票失败: ", httpResponse.status
[inline-code-end]