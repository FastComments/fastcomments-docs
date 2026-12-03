Quem votou em qual opção. Enquetes anônimas nunca respondem, enquetes somente para administradores respondem apenas para um administrador ou moderador.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| commentId | string | Sim |  |
| options | const GetPollVotersOptions& | Sim |  |

## Resposta

Retorna: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoterNamesSuccessResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPollVoters'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetPollVotersOptions options;
options.page = 0;
options.limit = 25;

api->getPollVoters(U("my-tenant-123"), U("comment-9f8a7b6c"), options)
    .then([](std::shared_ptr<GetPollVoterNamesSuccessResponse> response) {
        if (response) {
            auto voters = response->voters;
            for (const auto& voter : voters) {
                std::wcout << U("Voter: ") << voter.name << std::endl;
            }
        } else {
            std::wcerr << U("Failed to retrieve poll voters") << std::endl;
        }
    })
    .wait();
[inline-code-end]