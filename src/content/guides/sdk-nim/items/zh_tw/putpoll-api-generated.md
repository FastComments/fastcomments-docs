將投票附加到評論，或設定其已有投票的完整狀態。

選項依 id 進行比對：帶有現有選項 id 的選項會保留其票數（並採用新的標籤與位置），未帶 id 的選項會被新增，而清單中未包含的現有選項則會連同其票數一併移除。

在已有票數的投票上不保留任何現有選項 id 會刪除所有票數，因此需要 replaceVotes=true。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| commentPollPutInput | CommentPollPutInput | 否 |  |
| replaceVotes | bool | 否 |  |

## 回應

回傳：[`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## 範例

[inline-code-attrs-start title = 'putPoll 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]