谁投票给了哪个选项。匿名投票从不返回答案，仅限管理员的投票只对管理员或版主返回答案。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| options | GetPollVotersOptions | 否 |  |

## 响应

返回：[`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## 示例

[inline-code-attrs-start title = 'getPollVoters 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVoters(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotersOptions()
)

if response.isSome:
  let voters = response.get()
  echo "Poll voters retrieved successfully"
else:
  echo "Failed to retrieve poll voters: ", httpResponse.status
[inline-code-end]