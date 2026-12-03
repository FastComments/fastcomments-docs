Subskrybuje URL do zdarzenia komentarza (REST hook subscribe). Ponowna subskrypcja tego samego URL do tego samego
zdarzenia i domeny zwraca istniejącą subskrypcję. Dostarczenia są podpisywane HMAC, zobacz przewodnik
webhooks; starszy nagłówek `token` nigdy nie jest wysyłany do subskrypcji API.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| createWebhookParams | CreateWebhookParams | Nie |  |

## Odpowiedź

Zwraca: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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