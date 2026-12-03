Commenti recenti esattamente nel formato utilizzato dalle consegne webhook, per creare integrazioni (ad esempio dati di esempio Zapier). Ogni evento consegna lo stesso oggetto commento, quindi `event` deve solo essere valido.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| options | GetWebhookSamplePayloadsOptions | No |  |

## Risposta

Restituisce: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di getWebhookSamplePayloads'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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