Uredite anketo na mestu, pri čemer ohranite njene rezultate: spremenite vprašanje, preimenujte možnost, jo zaprite ali ponovno odprite,
ali spremenite, kdo lahko vidi volivce. Možnosti so naslovljene z id - za dodajanje, odstranjevanje ali prerazporeditev jih PUT s celotnim seznamom.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPatch | CommentPollPatch | Ne |  |

## Odgovor

Vrne: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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