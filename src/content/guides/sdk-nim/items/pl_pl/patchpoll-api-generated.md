Edytuj ankietę w miejscu, zachowując jej wyniki: zmień pytanie, zmień etykietę opcji, zamknij lub ponownie otwórz ankietę
albo zmień, kto może widzieć głosujących. Opcje są adresowane przez id - aby je dodać, usunąć lub zmienić ich kolejność, wyślij PUT z pełną listą.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| commentId | string | Tak |  |
| commentPollPatch | CommentPollPatch | Nie |  |

## Odpowiedź

Zwraca: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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