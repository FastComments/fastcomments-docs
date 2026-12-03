## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 否 |  |

## 回應

回傳:[`Option[GetPollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_vote_response.nim)

## 範例

[inline-code-attrs-start title = 'getPollVote 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)
if response.isSome:
  let pollVote = response.get()
  echo "Poll vote retrieved successfully"
else:
  echo "Failed to retrieve poll vote: ", httpResponse.status
[inline-code-end]