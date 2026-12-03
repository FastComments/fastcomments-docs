Abonneert een URL op een comment-gebeurtenis (REST hook subscribe). Het opnieuw abonneren van dezelfde URL op dezelfde
gebeurtenis en hetzelfde domein geeft de bestaande subscription terug. Leveringen zijn HMAC ondertekend, zie de
webhooks gids; de legacy `token` header wordt nooit verzonden naar API subscriptions.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createWebhookParams | CreateWebhookParams | Nee |  |

## Response

Geeft terug: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'createWebhook Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
  echo "Webhook created successfully"
else:
  echo "Webhook creation failed"
[inline-code-end]