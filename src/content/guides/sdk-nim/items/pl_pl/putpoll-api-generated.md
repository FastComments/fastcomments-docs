Dołącz ankietę do komentarza lub ustaw pełny stan ankiety, którą już posiada.

Opcje są dopasowywane po id: opcja wysłana z id istniejącej opcji zachowuje swoje głosy (i przyjmuje nową etykietę oraz pozycję), opcja wysłana bez id jest dodawana, a istniejące opcje pominięte na liście są usuwane wraz z oddanymi na nie głosami.

Usunięcie wszystkich istniejących id opcji z ankiety, która ma głosy, powoduje usunięcie wszystkich z nich, więc wymaga to replaceVotes=true.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| commentId | string | Tak |  |
| commentPollPutInput | CommentPollPutInput | Nie |  |
| replaceVotes | bool | Nie |  |

## Odpowiedź

Zwraca: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład putPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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