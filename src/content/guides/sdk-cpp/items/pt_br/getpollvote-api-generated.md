## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| id | string | Sim |  |

## Resposta

Retorna: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoteResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t voteId = U("poll-vote-8f2b4c");

api->getPollVote(tenantId, voteId)
    .then([](std::shared_ptr<GetPollVoteResponse> response) {
        if (response != nullptr) {
            ucout << U("Voto da enquete recuperado com sucesso.") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Erro ao recuperar o voto da enquete: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]