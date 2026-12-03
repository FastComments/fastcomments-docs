Redigér en afstemning på stedet, og bevar dens stemmetællinger: ændr spørgsmålet, giv en mulighed nyt navn, luk eller genåbn den,
eller ændr hvem der kan se vælgerne. Muligheder adresseres via id - for at tilføje, fjerne eller omarrangere dem, skal du PUT'e hele listen.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| commentPollPatch | CommentPollPatch | Nej |  |

## Svar

Returnerer: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Eksempel

[inline-code-attrs-start title = 'patchPoll Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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