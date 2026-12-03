Izmenite anketu na mestu, zadržavajući njene rezultate: promenite pitanje, preimenujte opciju, zatvorite je ili je ponovo otvorite,
ili promenite ko može da vidi glasače. Opcije se adresiraju po id - da biste ih dodali, uklonili ili prerasporedili, pošaljite PUT sa celom listom.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPatch | CommentPollPatch | Ne |  |

## Odgovor

Vraća: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Primer

[inline-code-attrs-start title = 'patchPoll primer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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