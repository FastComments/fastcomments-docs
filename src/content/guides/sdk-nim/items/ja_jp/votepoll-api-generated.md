## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| commentId | string | はい |  |
| votePollBody | VotePollBody | いいえ |  |
| options | VotePollOptions | いいえ |  |

## レスポンス

戻り値: [`Option[VotePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_vote_poll_response.nim)

## 例

[inline-code-attrs-start title = 'votePoll の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.votePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  votePollBody = VotePollBody(optionId = "option-1"),
  options = VotePollOptions()
)

if response.isSome:
  let pollResponse = response.get()
  echo "投票が正常に記録されました"
else:
  echo "投票に失敗しました: ", httpResponse.status
[inline-code-end]