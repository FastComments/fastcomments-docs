Нещодавні коментарі точно в тому вигляді, який використовують доставки вебхуків, для побудови інтеграцій (наприклад, зразки даних для
Zapier). Кожна подія доставляє той самий об'єкт коментаря, тому `event` має бути лише валідним.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| options | GetWebhookSamplePayloadsOptions | Ні |  |

## Відповідь

Повертає: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад getWebhookSamplePayloads'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getWebhookSamplePayloads(
  tenantId = "my-tenant-123",
  options = GetWebhookSamplePayloadsOptions()
)

if response.isSome:
  let samplePayloads = response.get()
  echo "Sample payloads retrieved successfully"
  echo samplePayloads
else:
  echo "Failed to retrieve sample payloads"
  echo httpResponse.status
[inline-code-end]