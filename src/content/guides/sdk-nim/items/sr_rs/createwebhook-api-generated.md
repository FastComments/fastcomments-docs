Претплаћује URL на догађај коментара (REST hook subscribe). Понављање претплате истог URL-а на исти
догађај и домен враћа постојећу претплату. Испоруке су потписане HMAC-ом, погледајте водич за
webhooks; застарели `token` заглавље се никада не шаље API претплатама.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createWebhookParams | CreateWebhookParams | Не |  |

## Одговор

Враћа: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Пример

[inline-code-attrs-start title = 'createWebhook пример'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
  echo "Webhook је успешно креиран"
else:
  echo "Креирање Webhook-а није успело"
[inline-code-end]