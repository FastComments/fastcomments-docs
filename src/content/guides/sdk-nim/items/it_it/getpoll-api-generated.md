## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| commentId | string | Sì |  |

## Risposta

Restituisce: [`Option[GetPollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-4f8a2b1c9d"
)

if response.isSome:
  let poll = response.get()
  echo "Poll retrieved successfully: ", poll.pollId
else:
  echo "Poll not found. HTTP status: ", httpResponse.status
[inline-code-end]