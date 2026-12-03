Die einzelnen Stimmen hinter den Ergebnissen einer Umfrage, älteste zuerst.

Eine Umfrage gehört zu einem Kommentar, daher werden Stimmen immer eine Umfrage nach der anderen gelesen - commentId ist erforderlich. Das
hält jede Abfrage auf den Indizes, die die Sammlung bereits hat.

Folgt der Privatsphäre der Umfrage: Die Stimmen einer anonymen Umfrage können nicht gelesen werden (poll-anonymous), weder hier noch per ID.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| options | GetPollVotesOptions | Nein |  |

## Antwort

Gibt zurück: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## Beispiel

[inline-code-attrs-start title = 'getPollVotes Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVotes(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotesOptions()
)

if response.isSome:
  let pollVotes = response.get()
  echo "Found ", pollVotes.votes.len, " votes"
else:
  echo "Failed to fetch poll votes: ", httpResponse.status
[inline-code-end]