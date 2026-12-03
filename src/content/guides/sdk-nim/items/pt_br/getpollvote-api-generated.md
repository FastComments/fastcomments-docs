## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| id | string | Não |  |

## Resposta

Retorna: [`Option[GetPollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_vote_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)
if response.isSome:
  let pollVote = response.get()
  echo "Voto da enquete recuperado com sucesso"
else:
  echo "Falha ao recuperar o voto da enquete: ", httpResponse.status
[inline-code-end]