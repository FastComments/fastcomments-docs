Абонира URL към събитие за коментар (REST hook subscribe). Повторно абониране на същия URL за същото събитие и домейн връща съществуващия абонамент. Доставките са подписани с HMAC, вижте ръководството за webhooks; legacy хедърът `token` никога не се изпраща към API абонаменти.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createWebhookParams | CreateWebhookParams | Не |  |

## Отговор

Връща: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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