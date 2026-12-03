URL을 댓글 이벤트에 구독시킵니다(REST hook 구독). 동일한 URL을 동일한 이벤트와 도메인에 다시 구독하면 기존 구독이 반환됩니다. 전달 내용은 HMAC으로 서명되며, 자세한 내용은 웹훅 가이드를 참조하세요. 레거시 `token` 헤더는 API 구독에는 절대 전송되지 않습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createWebhookParams | CreateWebhookParams | 아니요 |  |

## 응답

반환값: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## 예제

[inline-code-attrs-start title = 'createWebhook 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhookResponse, httpResponse) = client.createWebhook(
  tenantId = "my-tenant-123",
  createWebhookParams = CreateWebhookParams(
    url = "https://example.com/hooks/fastcomments",
    events = @["comment.created", "comment.approved"],
    isActive = true
  )
)

if webhookResponse.isSome:
  echo "웹훅이 성공적으로 생성되었습니다"
else:
  echo "웹훅 생성에 실패했습니다"
[inline-code-end]