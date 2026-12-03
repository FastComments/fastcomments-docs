Registra un voto su un sondaggio, oppure sposta un voto esistente su un'opzione diversa. Un votante ha al massimo un voto per
sondaggio, quindi chiamare questa funzione di nuovo per lo stesso votante sposta il suo voto invece di aggiungerne uno.

Rispetta le impostazioni dei sondaggi del sito: se il voto è consentito solo agli utenti registrati, un voto con soltanto un
anonUserId viene rifiutato, e i voti anonimi sono limitati per IP per sondaggio.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| createPollVoteBody | CreatePollVoteBody | No |  |

## Risposta

Restituisce: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Vote failed: ", httpResponse.status
[inline-code-end]