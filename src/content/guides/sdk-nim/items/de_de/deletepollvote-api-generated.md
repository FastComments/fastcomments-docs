Eine Stimme zurückziehen. Die Option, für die sie abgegeben wurde, erhält ihre Stimme zurück.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Nein |  |

## Antwort

Gibt zurück: [`Option[DeletePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_delete_poll_vote_response.nim)

## Beispiel

[inline-code-attrs-start title = 'deletePollVote Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)

if response.isSome:
  echo "Vote deleted successfully"
else:
  echo "Failed to delete vote, status: ", httpResponse.status
[inline-code-end]