Désabonnements (hook REST unsubscribe). Seuls les abonnements créés via cette API peuvent être
supprimés ici ; les webhooks gérés depuis le tableau de bord sont modifiés dans le tableau de bord.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| id | string | Non |  |

## Réponse

Retourne : [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de deleteWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteWebhook(
  tenantId = "my-tenant-123",
  id = "webhook-abc-456"
)

if response.isSome:
  echo "Webhook deleted successfully: ", response.get().status
else:
  echo "Request failed: ", httpResponse.status
[inline-code-end]