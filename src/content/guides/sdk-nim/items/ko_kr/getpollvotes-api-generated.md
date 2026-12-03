하나의 투표 집계 뒤에 있는 개별 투표 기록으로, 오래된 순서부터 정렬됩니다.

투표는 댓글에 속하므로, 투표 기록은 항상 한 번에 하나의 투표만 조회할 수 있습니다 - commentId가 필수입니다. 이를 통해 모든 쿼리가 컬렉션이 이미 보유한 인덱스를 사용하게 됩니다.

투표의 프라이버시 설정을 따릅니다: 익명 투표(poll-anonymous)의 투표 기록은 여기서나 id로 조회할 수 없습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 예 |  |
| options | GetPollVotesOptions | 아니요 |  |

## 응답

반환값: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## 예제

[inline-code-attrs-start title = 'getPollVotes 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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