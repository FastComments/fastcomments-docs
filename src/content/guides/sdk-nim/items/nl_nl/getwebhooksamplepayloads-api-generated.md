Recente reacties in exact dezelfde vorm als webhook-leveringen gebruiken, handig voor het bouwen van integraties (bijvoorbeeld Zapier
voorbeeldgegevens). Elke event levert hetzelfde commentaarobject, dus `event` hoeft alleen maar geldig te zijn.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | GetWebhookSamplePayloadsOptions | Nee |  |

## Response

Retourneert: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'getWebhookSamplePayloads Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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