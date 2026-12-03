Quién votó por qué opción. Las encuestas anónimas nunca responden, las encuestas solo para administradores responden únicamente para un administrador o moderador.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| commentId | string | Sí |  |
| options | const GetPollVotersOptions& | Sí |  |

## Respuesta

Devuelve: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoterNamesSuccessResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getPollVoters'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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