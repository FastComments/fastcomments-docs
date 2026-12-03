Seneste kommentarer i præcis samme form, som webhook-leveringer bruger, til at bygge integrationer (for eksempel Zapier
eksempeldata). Hver begivenhed leverer det samme kommentarobjekt, så `event` kun skal være gyldigt.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | GetWebhookSamplePayloadsOptions | Nej |  |

## Svar

Returnerer: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Eksempel

[inline-code-attrs-start title = 'getWebhookSamplePayloads Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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