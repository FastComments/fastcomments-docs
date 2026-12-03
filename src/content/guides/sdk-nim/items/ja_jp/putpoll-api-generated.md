コメントに投票(ポール)を添付するか、すでに添付されている投票の状態全体を設定します。

選択肢はidによって照合されます。既存の選択肢と同じidを持つ選択肢が送信された場合、その投票数は保持され(新しいラベルと位置が適用され)、idなしで送信された選択肢は追加され、リストに含まれていない既存の選択肢は、それに対して投じられた投票とともに削除されます。

投票が存在する投票から既存の選択肢のidをすべて除外すると、それらはすべて削除されるため、その場合は replaceVotes=true が必要です。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| commentId | string | はい |  |
| commentPollPutInput | CommentPollPutInput | いいえ |  |
| replaceVotes | bool | いいえ |  |

## レスポンス

戻り値: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## 例

[inline-code-attrs-start title = 'putPoll の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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