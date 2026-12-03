Pretplaćuje URL na događaj komentara (REST hook pretplata). Ponovna pretplata istog URL-a na isti
događaj i domenu vraća postojeću pretplatu. Isporuke su potpisane HMAC-om, pogledajte vodič za
webhooks; naslijeđeni `token` zaglavlje nikada se ne šalje API pretplatama.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createWebhookParams | CreateWebhookParams | Ne |  |

## Odgovor

Vraća: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Primjer

[inline-code-attrs-start title = 'createWebhook primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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