Modifica un sondaggio sul posto, mantenendo i suoi conteggi: cambia la domanda, rinomina un'opzione, chiudilo o riaprilo,
o cambia chi può vedere gli elettori. Le opzioni sono indirizzate per id - per aggiungerle, rimuoverle o riordinarle, esegui una PUT dell'intera lista.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| commentId | string | Sì |  |
| commentPollPatch | CommentPollPatch | No |  |

## Risposta

Restituisce: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.patchPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPatch = CommentPollPatch(question = "What's your favorite language?", choices = @["Nim", "Python", "Rust"], allowMultipleChoices = false)
)

if response.isSome:
  let savedPoll = response.get()
  echo "Poll saved with id: ", savedPoll.id
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]