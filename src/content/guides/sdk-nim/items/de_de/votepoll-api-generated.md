## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| votePollBody | VotePollBody | Nein |  |
| options | VotePollOptions | Nein |  |

## Antwort

Gibt zurück: [`Option[VotePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_vote_poll_response.nim)

## Beispiel

[inline-code-attrs-start title = 'votePoll Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.votePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  votePollBody = VotePollBody(optionId = "option-1"),
  options = VotePollOptions()
)

if response.isSome:
  let pollResponse = response.get()
  echo "Abstimmung erfolgreich erfasst"
else:
  echo "Abstimmung fehlgeschlagen: ", httpResponse.status
[inline-code-end]