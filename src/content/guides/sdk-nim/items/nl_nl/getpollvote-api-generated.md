## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Nee |  |

## Response

Geeft terug: [`Option[GetPollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_vote_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'getPollVote Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)
if response.isSome:
  let pollVote = response.get()
  echo "Poll vote retrieved successfully"
else:
  echo "Failed to retrieve poll vote: ", httpResponse.status
[inline-code-end]