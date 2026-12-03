Zapišite glas na anketi ili premjestite postojeći glas na drugu opciju. Glasatelj ima najviše jedan glas po
anketi, pa ponovni poziv za istog glasatelja premješta njegov glas umjesto da dodaje novi.

Ovo poštuje postavke anketa stranice: ako je glasovanje ograničeno samo na prijavljene korisnike, glas samo s
anonUserId je odbijen, a anonimni glasovi imaju ograničenje broja zahtjeva po IP adresi po anketi.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createPollVoteBody | CreatePollVoteBody | Ne |  |

## Odgovor

Vraća: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Primjer

[inline-code-attrs-start title = 'createPollVote primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Glasanje nije uspjelo: ", httpResponse.status
[inline-code-end]