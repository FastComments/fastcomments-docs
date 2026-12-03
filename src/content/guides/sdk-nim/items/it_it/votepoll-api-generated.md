## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| commentId | string | Sì |  |
| votePollBody | VotePollBody | No |  |
| options | VotePollOptions | No |  |

## Risposta

Restituisce: [`Option[VotePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_vote_poll_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di votePoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.votePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  votePollBody = VotePollBody(optionId = "option-1"),
  options = VotePollOptions()
)

if response.isSome:
  let pollResponse = response.get()
  echo "Voto registrato con successo"
else:
  echo "Voto fallito: ", httpResponse.status
[inline-code-end]