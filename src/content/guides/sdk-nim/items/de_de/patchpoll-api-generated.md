Bearbeiten Sie eine Umfrage direkt, ohne die Stimmen zu verlieren: Ändern Sie die Frage, benennen Sie eine Option um, schließen Sie sie oder öffnen Sie sie wieder,
oder ändern Sie, wer die Wähler sehen darf. Optionen werden über die id adressiert - um sie hinzuzufügen, zu entfernen oder neu anzuordnen, senden Sie die vollständige Liste per PUT.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| commentPollPatch | CommentPollPatch | Nein |  |

## Antwort

Gibt zurück: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Beispiel

[inline-code-attrs-start title = 'patchPoll Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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