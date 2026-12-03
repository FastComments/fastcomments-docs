Priložite anketu komentaru ili postavite kompletno stanje ankete koju već ima.

Opcije se uparuju po id: opcija poslata sa id-jem postojeće opcije zadržava svoje glasove (i preuzima novu oznaku i poziciju), opcija poslata bez id-ja se dodaje, a postojeće opcije koje nisu uključene u listu se uklanjaju zajedno sa glasovima datim na njima.

Ako se na anketi koja ima glasove ne zadrži nijedan id postojeće opcije, svi glasovi se brišu, pa za to treba replaceVotes=true.

## Parametri

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |
| commentPollPutInput | CommentPollPutInput | No |  |
| replaceVotes | bool | No |  |

## Odgovor

Vraća: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Primer

[inline-code-attrs-start title = 'putPoll Primer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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