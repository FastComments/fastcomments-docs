Tilmelder en URL til en kommentarhændelse (REST hook-tilmelding). Tilmelding af samme URL til samme
hændelse og domæne igen returnerer den eksisterende tilmelding. Leveringer er HMAC-signeret, se
webhooks-guiden; den ældre `token`-header sendes aldrig til API-tilmeldinger.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createWebhookParams | CreateWebhookParams | Nej |  |

## Svar

Returnerer: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Eksempel

[inline-code-attrs-start title = 'createWebhook Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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