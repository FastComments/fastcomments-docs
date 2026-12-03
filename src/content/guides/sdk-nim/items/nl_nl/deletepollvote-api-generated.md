Een stem intrekken. De optie waarop is gestemd krijgt de telling terug.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Nee |  |

## Response

Retourneert: [`Option[DeletePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_delete_poll_vote_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'deletePollVote Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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