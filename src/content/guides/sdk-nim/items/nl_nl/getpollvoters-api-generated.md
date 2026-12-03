Wie op welke optie heeft gestemd. Anonieme polls geven nooit antwoord, polls die alleen voor admins zijn geven alleen antwoord voor een admin of moderator.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| options | GetPollVotersOptions | Nee |  |

## Response

Retourneert: [`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'getPollVoters Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVoters(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotersOptions()
)

if response.isSome:
  let voters = response.get()
  echo "Poll voters retrieved successfully"
else:
  echo "Failed to retrieve poll voters: ", httpResponse.status
[inline-code-end]