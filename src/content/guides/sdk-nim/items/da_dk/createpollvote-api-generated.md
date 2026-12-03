Afgiv en stemme i en afstemning, eller flyt en eksisterende stemme til et andet svar. En vælger har højst én stemme pr.
afstemning, så et nyt kald for samme vælger flytter deres stemme i stedet for at tilføje en ny.

Dette følger sitets afstemningsindstillinger: hvis afstemning kun er for loggede brugere, afvises en stemme med kun en
anonUserId, og anonyme stemmer er hastighedsbegrænset pr. IP pr. afstemning.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createPollVoteBody | CreatePollVoteBody | Nej |  |

## Svar

Returnerer: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Eksempel

[inline-code-attrs-start title = 'createPollVote Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Stemme mislykkedes: ", httpResponse.status
[inline-code-end]