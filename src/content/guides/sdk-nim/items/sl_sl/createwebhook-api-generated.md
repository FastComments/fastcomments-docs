Naroči URL na dogodek komentarja (REST hook subscribe). Če isti URL znova naročite na isti dogodek in domeno, se vrne obstoječa naročnina. Dostave so podpisane s HMAC, glejte vodič za webhooks; zastarela glava `token` nikoli ni poslana pri API naročninah.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createWebhookParams | CreateWebhookParams | Ne |  |

## Odgovor

Vrne: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
  echo "Webhook uspešno ustvarjen"
else:
  echo "Ustvarjanje webhooka ni uspelo"
[inline-code-end]