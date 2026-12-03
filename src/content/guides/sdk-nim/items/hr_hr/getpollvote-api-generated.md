## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| id | string | Ne |  |

## Odgovor

Vraća: [`Option[GetPollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_vote_response.nim)

## Primjer

[inline-code-attrs-start title = 'getPollVote primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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