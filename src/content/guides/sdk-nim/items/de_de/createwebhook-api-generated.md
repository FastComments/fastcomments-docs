Abonniert eine URL für ein Kommentarereignis (REST-Hook-Abonnement). Wird dieselbe URL erneut für dasselbe
Ereignis und dieselbe Domain abonniert, wird das bestehende Abonnement zurückgegeben. Zustellungen sind HMAC-signiert, siehe
Webhooks-Leitfaden; der veraltete `token`-Header wird niemals an API-Abonnements gesendet.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createWebhookParams | CreateWebhookParams | Nein |  |

## Antwort

Gibt zurück: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Beispiel

[inline-code-attrs-start title = 'createWebhook Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
  echo "Webhook erfolgreich erstellt"
else:
  echo "Erstellung des Webhooks fehlgeschlagen"
[inline-code-end]