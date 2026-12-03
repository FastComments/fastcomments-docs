投票をその場で編集し、集計結果を保持します: 質問の変更、選択肢のラベル変更、投票の締め切り・再開、投票者を誰が閲覧できるかの変更などが可能です。選択肢は id で指定されます - 追加、削除、並べ替えを行うには、PUT でリスト全体を送信してください。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| commentId | string | はい |  |
| commentPollPatch | CommentPollPatch | いいえ |  |

## レスポンス

戻り値: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## 例

[inline-code-attrs-start title = 'patchPoll の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.patchPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPatch = CommentPollPatch(question = "What's your favorite language?", choices = @["Nim", "Python", "Rust"], allowMultipleChoices = false)
)

if response.isSome:
  let savedPoll = response.get()
  echo "Poll saved with id: ", savedPoll.id
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]