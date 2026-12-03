Edite uma enquete no local, mantendo suas contagens: altere a pergunta, renomeie uma opção, feche ou reabra a enquete,
ou mude quem pode ver os eleitores. As opções são endereçadas por id - para adicionar, remover ou reordená-las, faça PUT da lista completa.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| commentId | string | Sim |  |
| commentPollPatch | CommentPollPatch | Sim |  |

## Resposta

Retorna: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de patchPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-8f3a2b1c");

CommentPollPatch pollPatch;
pollPatch.setVoteCount(5);
pollPatch.setUserVote(U("option-1"));

api->patchPoll(tenantId, commentId, pollPatch).then([](std::shared_ptr<SavePollResponse> response) {
    if (response->getStatus() == U("success")) {
        ucout << U("Enquete atualizada com sucesso") << std::endl;
    } else {
        ucout << U("Falha ao atualizar a enquete") << std::endl;
    }
});
[inline-code-end]