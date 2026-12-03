投票に投票記録を行う、または既存の投票を別の選択肢に移動します。投票者は1つの投票につき最大1票しか持てないため、同じ投票者に対して再度このAPIを呼び出すと、票を追加するのではなく移動されます。

サイトの投票設定に従います: 投票がログインユーザーのみに制限されている場合、anonUserIdだけの投票は拒否され、匿名投票はIPごと・投票ごとにレート制限されます。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| createPollVoteBody | CreatePollVoteBody | いいえ |  |

## レスポンス

戻り値: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## 例

[inline-code-attrs-start title = 'createPollVote の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Vote failed: ", httpResponse.status
[inline-code-end]