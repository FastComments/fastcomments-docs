Einen Umfrage (Poll) an einen Kommentar anhängen oder den vollständigen Zustand der Umfrage festlegen, die er bereits hat.

Optionen werden anhand der id abgeglichen: Eine Option, die mit der id einer bestehenden Option gesendet wird, behält ihre Stimmen (und übernimmt das neue Label und die neue Position), eine Option ohne id wird hinzugefügt, und bestehende Optionen, die in der Liste fehlen, werden zusammen mit den auf sie abgegebenen Stimmen entfernt.

Wenn bei einer Umfrage mit Stimmen keine bestehenden Options-Ids beibehalten werden, werden alle gelöscht – dafür ist replaceVotes=true erforderlich.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| commentPollPutInput | CommentPollPutInput | Nein |  |
| replaceVotes | bool | Nein |  |

## Antwort

Gibt zurück: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Beispiel

[inline-code-attrs-start title = 'putPoll Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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