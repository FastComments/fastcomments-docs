Nedavni komentari u točno onom obliku koji koriste webhook dostave, za izgradnju integracija (na primjer Zapier
primjerni podaci). Svaki događaj dostavlja isti objekt komentara, tako da `event` samo mora biti valjan.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| options | GetWebhookSamplePayloadsOptions | Ne |  |

## Odgovor

Vraća: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Primjer

[inline-code-attrs-start title = 'getWebhookSamplePayloads primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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