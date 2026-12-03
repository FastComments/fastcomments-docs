Los votos individuales detrás de los totales de una encuesta, del más antiguo al más reciente.

Una encuesta pertenece a un comentario, por lo que los votos siempre se leen de una encuesta a la vez - commentId es obligatorio. Esto
mantiene cada consulta en los índices que la colección ya tiene.

Respeta la privacidad de la encuesta: los votos de una encuesta anónima no se pueden leer (poll-anonymous), ni aquí ni por id.

## Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| commentId | string | Sí |  |
| options | const GetPollVotesOptions& | Sí |  |

## Respuesta

Devuelve: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getPollVotes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetPollVotesOptions options;
options.limit = 25;

api->getPollVotes(U("my-tenant-123"), U("comment-a1b2c3"), options)
    .then([](std::shared_ptr<GetPollVotesResponse> response) {
        if (response && response->status == U("success")) {
            for (const auto& vote : response->votes) {
                ucout << U("Answer: ") << vote.answer << U(", Count: ") << vote.count << std::endl;
            }
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Failed to get poll votes: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    })
    .wait();
[inline-code-end]