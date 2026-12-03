Sottoscrive un URL a un evento di commento (REST hook subscribe). Sottoscrivere nuovamente lo stesso URL allo stesso
evento e dominio restituisce la sottoscrizione esistente. Le consegne sono firmate con HMAC, vedere la
guida ai webhooks; l'header legacy `token` non viene mai inviato alle sottoscrizioni API.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| createWebhookParams | CreateWebhookParams | No |  |

## Risposta

Restituisce: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
  echo "Webhook creato con successo"
else:
  echo "Creazione del webhook non riuscita"
[inline-code-end]