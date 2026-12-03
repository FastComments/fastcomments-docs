투표를 취소합니다. 투표가 이루어진 선택지는 집계를 다시 돌려받습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 아니요 |  |

## 응답

반환값: [`Option[DeletePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_delete_poll_vote_response.nim)

## 예제

[inline-code-attrs-start title = 'deletePollVote 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)

if response.isSome:
  echo "투표가 성공적으로 삭제되었습니다"
else:
  echo "투표 삭제 실패, 상태: ", httpResponse.status
[inline-code-end]