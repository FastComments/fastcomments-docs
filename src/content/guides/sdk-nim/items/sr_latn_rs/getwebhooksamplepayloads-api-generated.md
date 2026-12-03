Nedavni komentari u tačno onom obliku koji koriste webhook isporuke, za izgradnju integracija (na primer Zapier
primer podataka). Svaki događaj isporučuje isti objekat komentara, tako da `event` samo mora biti validan.

## Parametri

| Naziv | Tip | Obavezan | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| options | GetWebhookSamplePayloadsOptions | Ne |  |

## Odgovor

Vraća: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Primer

[inline-code-attrs-start title = 'getWebhookSamplePayloads Primer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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