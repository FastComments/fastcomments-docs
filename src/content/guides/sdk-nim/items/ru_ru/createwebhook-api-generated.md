Подписывает URL на событие комментариев (REST hook subscribe). Повторная подписка того же URL на то же
событие и домен возвращает существующую подписку. Доставки подписаны HMAC, см. руководство по вебхукам; устаревший заголовок `token` никогда не отправляется подпискам через API.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createWebhookParams | CreateWebhookParams | Нет |  |

## Ответ

Возвращает: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
  echo "Вебхук успешно создан"
else:
  echo "Не удалось создать вебхук"
[inline-code-end]