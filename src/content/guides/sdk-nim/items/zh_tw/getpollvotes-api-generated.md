單一投票背後的個別票數，由舊到新排列。

投票屬於某則留言，因此票數一次只能讀取一個投票 - commentId 為必填。這能確保每個查詢都使用集合已有的索引。

遵循投票的隱私設定：匿名投票的票數無法被讀取（poll-anonymous），無論是透過此端點或依 id 讀取。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| options | GetPollVotesOptions | 否 |  |

## 回應

回傳：[`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## 範例

[inline-code-attrs-start title = 'getPollVotes 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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