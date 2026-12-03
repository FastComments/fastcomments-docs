Pojedinačni glasovi iza zbirnih rezultata jedne ankete, od najstarijih ka novijima.

Anketa pripada komentaru, pa se glasovi uvek čitaju za jednu anketu istovremeno - commentId je obavezan. To
održava svaki upit na indeksima koje kolekcija već ima.

Poštuje privatnost ankete: glasovi anonimne ankete ne mogu se čitati (poll-anonymous), ni ovde ni po id-u.

## Parametri

| Naziv | Tip | Obavezan | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| options | GetPollVotesOptions | Ne |  |

## Odgovor

Vraća: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## Primer

[inline-code-attrs-start title = 'getPollVotes Primer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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