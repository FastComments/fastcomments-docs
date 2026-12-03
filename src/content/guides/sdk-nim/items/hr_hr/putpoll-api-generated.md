Priložite anketu komentaru ili postavite cijelo stanje ankete koju već ima.

Opcije se usklađuju po id: opcija poslana s id-em postojeće opcije zadržava svoje glasove (i preuzima novi
naziv i poziciju), opcija poslana bez id-a se dodaje, a postojeće opcije izostavljene s popisa
se uklanjaju zajedno s glasovima datima na njima.

Ako se na anketi koja ima glasove ne zadrži nijedan id postojeće opcije, svi se glasovi brišu, pa je za to potrebno replaceVotes=true.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPutInput | CommentPollPutInput | Ne |  |
| replaceVotes | bool | Ne |  |

## Odgovor

Vraća: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Primjer

[inline-code-attrs-start title = 'putPoll primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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