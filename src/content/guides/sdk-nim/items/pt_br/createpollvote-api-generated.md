Registre um voto em uma enquete ou mova um voto existente para uma opção diferente. Cada eleitor tem no máximo um voto por
enquete, portanto, chamar esta função novamente para o mesmo eleitor move o voto dele em vez de adicionar um novo.

Isto respeita as configurações de enquete do site: se a votação estiver definida apenas para usuários logados, um voto com apenas um
anonUserId é rejeitado, e votos anônimos são limitados por taxa por IP por enquete.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| createPollVoteBody | CreatePollVoteBody | Não |  |

## Resposta

Retorna: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Falha ao votar: ", httpResponse.status
[inline-code-end]