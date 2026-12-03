Zabeležite glas na anketi ili premestite postojeći glas na drugu opciju. Glasač ima najviše jedan glas po
anketi, tako da ponovno pozivanje za istog glasača premešta njegov glas umesto da dodaje novi.

Ovo poštuje podešavanja ankete sajta: ako je glasanje ograničeno samo na prijavljene korisnike, glas sa samo
anonUserId se odbija, a anonimni glasovi imaju ograničenje učestalosti po IP adresi po anketi.

## Parametri

| Ime | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createPollVoteBody | CreatePollVoteBody | Ne |  |

## Odgovor

Vraća: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Primer

[inline-code-attrs-start title = 'createPollVote Primer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Glasanje nije uspelo: ", httpResponse.status
[inline-code-end]