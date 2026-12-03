Скорошни коментари в точно формата, който използват доставките на уебхук, за изграждане на интеграции (например примерни данни за
Zapier). Всяко събитие доставя един и същ обект коментар, така че `event` само трябва да е валиден.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| options | GetWebhookSamplePayloadsOptions | Не |  |

## Отговор

Връща: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за getWebhookSamplePayloads'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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