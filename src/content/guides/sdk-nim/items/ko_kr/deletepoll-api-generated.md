댓글에서 투표를 제거하며, 해당 투표에 대한 모든 투표 기록도 함께 삭제합니다. 댓글 자체는 그대로 유지됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 예 |  |

## 응답

반환값: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## 예제

[inline-code-attrs-start title = 'deletePoll 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-8f3a2b"
)

if response.isSome:
  echo "Poll deleted successfully: ", response.get()
else:
  echo "Failed to delete poll, HTTP status: ", httpResponse.status
[inline-code-end]