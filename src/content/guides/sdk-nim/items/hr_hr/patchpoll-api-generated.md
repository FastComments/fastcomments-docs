Uredite anketu na mjestu, zadržavajući njezine rezultate: promijenite pitanje, preimenujte opciju, zatvorite je ili je ponovno otvorite,
ili promijenite tko može vidjeti glasače. Opcije se adresiraju po id-u - za dodavanje, uklanjanje ili preraspoređivanje, pošaljite PUT cijeli popis.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPatch | CommentPollPatch | Ne |  |

## Odgovor

Vraća: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Primjer

[inline-code-attrs-start title = 'patchPoll primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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