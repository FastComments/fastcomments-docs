## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| commentId | string | Sim |  |

## Resposta

Retorna: [`GetPollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = utility::conversions::to_string_t("my-tenant-123");
utility::string_t commentId = utility::conversions::to_string_t("comment-8f3a2b");

api->getPoll(tenantId, commentId)
    .then([](std::shared_ptr<GetPollResponse> response) {
        if (response != nullptr) {
            ucout << U("Enquete recuperada com sucesso.") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Erro: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]