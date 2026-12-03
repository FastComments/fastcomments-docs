Listet die für den Tenant konfigurierten Webhooks auf, sowohl dashboard-verwaltete Einträge als auch API-Abonnements.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | GetWebhooksOptions | Nein |  |

## Antwort

Gibt zurück: [`Option[GetWebhooksResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhooks_response.nim)

## Beispiel

[inline-code-attrs-start title = 'getWebhooks Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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