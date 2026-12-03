Neueste Kommentare in exakt der Form, wie Webhook-Zustellungen sie verwenden, zum Aufbau von Integrationen (zum Beispiel Zapier-Beispieldaten). Jedes Ereignis liefert dasselbe Kommentarobjekt, daher muss `event` nur gültig sein.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | GetWebhookSamplePayloadsOptions | Nein |  |

## Antwort

Gibt zurück: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Beispiel

[inline-code-attrs-start title = 'getWebhookSamplePayloads Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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