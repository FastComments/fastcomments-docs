Stimmen Sie über eine Umfrage ab oder verschieben Sie eine bestehende Stimme zu einer anderen Option. Ein Wähler hat höchstens eine Stimme pro Umfrage. Ein erneuter Aufruf für denselben Wähler verschiebt daher seine Stimme, anstatt eine weitere hinzuzufügen.

Dies folgt den Umfrageeinstellungen der Website: Wenn die Abstimmung nur angemeldeten Benutzern erlaubt ist, wird eine Stimme mit nur einer anonUserId abgelehnt, und anonyme Stimmen werden pro IP pro Umfrage ratenbegrenzt.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createPollVoteBody | CreatePollVoteBody | Nein |  |

## Antwort

Gibt zurück: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Beispiel

[inline-code-attrs-start title = 'createPollVote Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Abstimmung fehlgeschlagen: ", httpResponse.status
[inline-code-end]