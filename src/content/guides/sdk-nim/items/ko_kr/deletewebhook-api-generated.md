구독 취소 (REST hook unsubscribe). 이 API를 통해 생성된 구독만 여기서 삭제할 수 있으며, 대시보드에서 관리되는 웹훅은 대시보드에서 편집합니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 아니요 |  |

## 응답

반환값: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## 예제

[inline-code-attrs-start title = 'deleteWebhook 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteWebhook(
  tenantId = "my-tenant-123",
  id = "webhook-abc-456"
)

if response.isSome:
  echo "웹훅이 성공적으로 삭제되었습니다: ", response.get().status
else:
  echo "요청이 실패했습니다: ", httpResponse.status
[inline-code-end]