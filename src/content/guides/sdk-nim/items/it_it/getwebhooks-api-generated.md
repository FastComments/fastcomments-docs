Elenca i webhook configurati per il tenant, sia le righe gestite dalla dashboard che le sottoscrizioni API.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| options | GetWebhooksOptions | No |  |

## Risposta

Restituisce: [`Option[GetWebhooksResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhooks_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di getWebhooks'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhooksResponse, httpResponse) = client.getWebhooks(
  tenantId = "my-tenant-123",
  options = GetWebhooksOptions()
)

if webhooksResponse.isSome:
  let webhooks = webhooksResponse.get()
  echo "Found webhooks"
else:
  echo "Failed to fetch webhooks: ", httpResponse.status
[inline-code-end]