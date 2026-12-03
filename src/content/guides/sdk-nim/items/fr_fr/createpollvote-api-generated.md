Enregistrez un vote sur un sondage, ou déplacez un vote existant vers une autre option. Un votant a au plus un vote par
sondage, donc appeler cette fonction à nouveau pour le même votant déplace son vote plutôt que d'en ajouter un.

Ceci respecte les paramètres de sondage du site : si le vote est réservé aux utilisateurs connectés, un vote avec
seulement un anonUserId est rejeté, et les votes anonymes sont limités en débit par IP et par sondage.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| createPollVoteBody | CreatePollVoteBody | Non |  |

## Réponse

Retourne : [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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