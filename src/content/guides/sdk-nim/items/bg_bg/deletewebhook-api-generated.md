Отписвания (REST hook unsubscribe). Тук могат да бъдат изтривани само абонаменти, създадени чрез този API; уебхуковете, управлявани от дашборда, се редактират в дашборда.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| id | string | Не |  |

## Отговор

Връща: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за deleteWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteWebhook(
  tenantId = "my-tenant-123",
  id = "webhook-abc-456"
)

if response.isSome:
  echo "Уебхукът е изтрит успешно: ", response.get().status
else:
  echo "Заявката не бе успешна: ", httpResponse.status
[inline-code-end]