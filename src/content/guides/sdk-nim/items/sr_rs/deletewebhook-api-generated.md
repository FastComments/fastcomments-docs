Одјава (REST hook unsubscribe). Овде се могу обрисати само претплате направљене преко овог API-ја; вебхукови управљани са контролне табле се уређују на контролној табли.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| id | string | Не |  |

## Одговор

Враћа: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за deleteWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteWebhook(
  tenantId = "my-tenant-123",
  id = "webhook-abc-456"
)

if response.isSome:
  echo "Webhook deleted successfully: ", response.get().status
else:
  echo "Request failed: ", httpResponse.status
[inline-code-end]