Collega un sondaggio a un commento, o imposta lo stato completo del sondaggio che possiede già.

Le opzioni vengono abbinate tramite id: un'opzione inviata con l'id di un'opzione esistente mantiene i suoi voti (e assume la
nuova etichetta e posizione), un'opzione inviata senza id viene aggiunta, e le opzioni esistenti omesse dall'elenco
vengono rimosse insieme ai voti espressi su di esse.

Non mantenere nessun id di opzione esistente su un sondaggio che ha voti li cancella tutti, quindi è necessario replaceVotes=true.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| commentId | string | Sì |  |
| commentPollPutInput | CommentPollPutInput | No |  |
| replaceVotes | bool | No |  |

## Risposta

Restituisce: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di putPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]