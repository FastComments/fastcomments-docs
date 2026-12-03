Підписує URL на подію коментаря (REST hook subscribe). Повторна підписка того самого URL на ту саму подію та домен повертає наявну підписку. Доставки підписуються HMAC, див. посібник із webhooks; застарілий заголовок `token` ніколи не надсилається підпискам через API.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| createWebhookParams | CreateWebhookParams | Ні |  |

## Відповідь

Повертає: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
  echo "Webhook created successfully"
else:
  echo "Webhook creation failed"
[inline-code-end]