Os votos individuais por trás da contagem de uma enquete, do mais antigo para o mais recente.

Uma enquete pertence a um comentário, então os votos são sempre lidos uma enquete por vez - commentId é obrigatório. Isso
mantém cada consulta nos índices que a coleção já possui.

Obedece à privacidade da enquete: os votos de uma enquete anônima não podem ser lidos (poll-anonymous), aqui ou por id.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| commentId | string | Sim |  |
| options | GetPollVotesOptions | Não |  |

## Resposta

Retorna: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPollVotes'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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