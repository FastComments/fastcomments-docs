## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 예 |  |
| votePollBody | VotePollBody | 아니요 |  |
| options | VotePollOptions | 아니요 |  |

## 응답

반환값: [`Option[VotePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_vote_poll_response.nim)

## 예제

[inline-code-attrs-start title = 'votePoll 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.votePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  votePollBody = VotePollBody(optionId = "option-1"),
  options = VotePollOptions()
)

if response.isSome:
  let pollResponse = response.get()
  echo "투표가 성공적으로 기록되었습니다"
else:
  echo "투표 실패: ", httpResponse.status
[inline-code-end]