Abonne une URL à un événement de commentaire (abonnement REST hook). Abonner à nouveau la même URL au même
événement et domaine renvoie l'abonnement existant. Les livraisons sont signées avec HMAC, voir le
guide des webhooks ; l'en-tête historique `token` n'est jamais envoyé aux abonnements API.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| createWebhookParams | CreateWebhookParams | Non |  |

## Réponse

Renvoie : [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhookResponse, httpResponse) = client.createWebhook(
  tenantId = "my-tenant-123",
  createWebhookParams = CreateWebhookParams(
    url = "https://example.com/hooks/fastcomments",
    events = @["comment.created", "comment.approved"],
    isActive = true
  )
)

if webhookResponse.isSome:
  echo "Webhook créé avec succès"
else:
  echo "Échec de la création du webhook"
[inline-code-end]