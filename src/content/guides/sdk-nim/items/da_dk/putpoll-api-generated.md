Vedhæft en afstemning til en kommentar, eller sæt den fulde tilstand for den afstemning, den allerede har.

Svarmuligheder matches efter id: en mulighed sendt med id'et for en eksisterende mulighed bevarer sine stemmer (og får den
nye label og position), en mulighed sendt uden id tilføjes, og eksisterende muligheder, der udelades fra listen,
fjernes sammen med de afgivne stemmer på dem.

Hvis ingen eksisterende muligheds-id'er beholdes på en afstemning, der har stemmer, slettes alle af dem, så det kræver replaceVotes=true.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| commentPollPutInput | CommentPollPutInput | Nej |  |
| replaceVotes | bool | Nej |  |

## Svar

Returnerer: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Eksempel

[inline-code-attrs-start title = 'putPoll Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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