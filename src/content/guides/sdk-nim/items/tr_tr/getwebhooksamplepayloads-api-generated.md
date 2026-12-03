Webhook teslimatlarının kullandığı tam biçimde son yorumlar, entegrasyonlar oluşturmak için (örneğin Zapier
örnek verisi). Her olay aynı yorum nesnesini teslim eder, bu nedenle `event` yalnızca geçerli olmak zorundadır.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| options | GetWebhookSamplePayloadsOptions | Hayır |  |

## Yanıt

Döndürür: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Örnek

[inline-code-attrs-start title = 'getWebhookSamplePayloads Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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