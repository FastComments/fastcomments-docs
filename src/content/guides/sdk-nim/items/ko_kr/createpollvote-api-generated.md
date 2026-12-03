투표(poll)에 새 투표를 기록하거나, 기존 투표를 다른 선택지로 이동합니다. 투표자는 투표당 최대 하나의 표만 가질 수 있으므로, 동일한 투표자에 대해 이 API를 다시 호출하면 표가 추가되는 것이 아니라 기존 표가 이동합니다.

이 API는 사이트의 투표 설정을 따릅니다. 투표가 로그인 사용자로만 제한되어 있는 경우 anonUserId만 포함된 투표는 거부되며, 익명 투표는 IP별 투표별로 속도 제한이 적용됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createPollVoteBody | CreatePollVoteBody | 아니요 |  |

## 응답

반환값: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## 예제

[inline-code-attrs-start title = 'createPollVote 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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