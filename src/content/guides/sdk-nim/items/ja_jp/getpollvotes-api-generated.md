1つの投票の集計を構成する個々の投票。古いものから順に表示されます。

投票はコメントに属するため、投票は常に1つの投票(ポール)ずつ読み取られます - commentId は必須です。これにより、すべてのクエリがコレクションが既に持っているインデックスを使用します。

投票のプライバシー設定に従います:匿名投票の投票内容は読み取ることができません(poll-anonymous)。ここでも、id による取得でも同様です。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| commentId | string | はい |  |
| options | GetPollVotesOptions | いいえ |  |

## レスポンス

戻り値: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## 例

[inline-code-attrs-start title = 'getPollVotes の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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