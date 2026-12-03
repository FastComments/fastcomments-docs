Commentaires récents exactement sous la forme utilisée par les livraisons de webhooks, pour faciliter la création d'intégrations (par exemple les données d'exemple Zapier). Chaque événement livre le même objet commentaire, donc seul `event` doit être valide.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| options | GetWebhookSamplePayloadsOptions | Non |  |

## Réponse

Retourne : [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de getWebhookSamplePayloads'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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