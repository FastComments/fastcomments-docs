Anexa uma enquete a um comentário ou define o estado completo da enquete que ele já possui.

As opções são correspondidas por id: uma opção enviada com o id de uma opção existente mantém seus votos (e assume a
nova etiqueta e posição), uma opção enviada sem id é adicionada, e as opções existentes omitidas da lista
são removidas junto com os votos nelas registrados.

Não manter nenhum id de opção existente em uma enquete que possui votos exclui todos eles, então isso requer replaceVotes=true.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| commentId | string | Sim |  |
| commentPollPutInput | CommentPollPutInput | Sim |  |
| replaceVotes | bool | Não |  |

## Resposta

Retorna: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CommentPollPutInput pollInput;
pollInput.setAnswerId(U("answer-4821"));

api->putPoll(
    utility::string_t(U("my-tenant-123")),
    utility::string_t(U("comment-987654321")),
    pollInput,
    boost::optional<bool>(false)
).then([](pplx::task<std::shared_ptr<SavePollResponse>> task) {
    try {
        auto response = task.get();
        if (response->status == U("success")) {
            ucout << U("Poll vote saved successfully") << std::endl;
        }
    } catch (const std::exception& e) {
        ucout << U("Error: ") << e.what() << std::endl;
    }
});
[inline-code-end]