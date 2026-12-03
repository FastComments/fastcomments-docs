Anulowanie subskrypcji (REST hook unsubscribe). Tutaj można usuwać tylko subskrypcje utworzone za pomocą tego API; webhooki zarządzane z pulpitu są edytowane w pulpicie.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| id | string | Nie |  |

## Odpowiedź

Zwraca: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład deleteWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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