Adjunta una encuesta a un comentario, o establece el estado completo de la encuesta que ya tiene.

Las opciones se emparejan por id: una opción enviada con el id de una opción existente conserva sus votos (y toma la
nueva etiqueta y posición), una opción enviada sin id se añade, y las opciones existentes que se omitan de la lista
se eliminan junto con los votos emitidos sobre ellas.

No conservar ningún id de opción existente en una encuesta que tenga votos elimina todos los votos, por lo que eso requiere replaceVotes=true.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| commentId | string | Sí |  |
| commentPollPutInput | CommentPollPutInput | Sí |  |
| replaceVotes | bool | No |  |

## Respuesta

Devuelve: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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