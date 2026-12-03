Anexa uma enquete a um comentário, ou define o estado completo da enquete que ele já possui.

As opções são correspondidas por id: uma opção enviada com o id de uma opção existente mantém seus votos (e assume a
nova etiqueta e posição), uma opção enviada sem id é adicionada, e as opções existentes deixadas de fora da lista
são removidas junto com os votos nelas registrados.

Não manter nenhum id de opção existente em uma enquete que possui votos exclui todos eles, então isso requer replaceVotes=true.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| commentId | string | Sim |  |
| commentPollPutInput | CommentPollPutInput | Não |  |
| replaceVotes | bool | Não |  |

## Resposta

Retorna: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de putPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]