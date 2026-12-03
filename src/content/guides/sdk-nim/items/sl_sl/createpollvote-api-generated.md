Oddajte glas na anketi, ali premaknite obstoječi glas na drugo možnost. Glasovalec ima največ en glas na
anketo, zato ponovni klic za istega glasovalca premakne njegov glas, namesto da bi ga dodal.

To upošteva nastavitve anket spletnega mesta: če je glasovanje omogočeno samo prijavljenim uporabnikom, je glas
s samo anonUserId zavrnjen, anonimni glasovi pa so omejeni s hitrostjo na IP na anketo.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createPollVoteBody | CreatePollVoteBody | Ne |  |

## Odgovor

Vrne: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Glasovanje ni uspelo: ", httpResponse.status
[inline-code-end]