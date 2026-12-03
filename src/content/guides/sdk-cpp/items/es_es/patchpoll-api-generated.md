Edita una encuesta en su lugar, manteniendo sus recuentos: cambia la pregunta, renombra una opción, ciérrala o reábrela,
o cambia quién puede ver los votantes. Las opciones se identifican por id - para añadir, eliminar o reordenarlas, envía PUT con la lista completa.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| commentId | string | Sí |  |
| commentPollPatch | CommentPollPatch | Sí |  |

## Respuesta

Devuelve: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de patchPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-8f3a2b1c");

CommentPollPatch pollPatch;
pollPatch.setVoteCount(5);
pollPatch.setUserVote(U("option-1"));

api->patchPoll(tenantId, commentId, pollPatch).then([](std::shared_ptr<SavePollResponse> response) {
    if (response->getStatus() == U("success")) {
        ucout << U("Poll updated successfully") << std::endl;
    } else {
        ucout << U("Failed to update poll") << std::endl;
    }
});
[inline-code-end]