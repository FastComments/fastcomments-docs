투표의 집계를 유지한 채 투표를 그 자리에서 편집합니다: 질문을 변경하거나, 선택지의 라벨을 바꾸거나, 투표를 닫거나 다시 열거나, 투표자를 볼 수 있는 대상을 변경할 수 있습니다. 선택지는 id로 지정됩니다 - 선택지를 추가, 삭제 또는 재정렬하려면 전체 목록을 PUT으로 전송하세요.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 예 |  |
| commentPollPatch | CommentPollPatch | 아니요 |  |

## 응답

반환값: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## 예제

[inline-code-attrs-start title = 'patchPoll 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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