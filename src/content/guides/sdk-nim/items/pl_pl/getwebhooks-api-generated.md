Wyświetla listę webhooków skonfigurowanych dla tenanta, obejmując zarówno wiersze zarządzane z pulpitu nawigacyjnego, jak i subskrypcje API.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| options | GetWebhooksOptions | Nie |  |

## Odpowiedź

Zwraca: [`Option[GetWebhooksResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhooks_response.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład getWebhooks'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhooksResponse, httpResponse) = client.getWebhooks(
  tenantId = "my-tenant-123",
  options = GetWebhooksOptions()
)

if webhooksResponse.isSome:
  let webhooks = webhooksResponse.get()
  echo "Found webhooks"
else:
  echo "Failed to fetch webhooks: ", httpResponse.status
[inline-code-end]