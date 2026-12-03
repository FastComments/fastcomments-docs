Edita una encuesta en su lugar, manteniendo sus recuentos: cambia la pregunta, renombra una opción, ciérrala o reábrela,
o cambia quién puede ver los votantes. Las opciones se identifican por id - para añadir, eliminar o reordenarlas, haz PUT de la lista completa.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| commentId | string | Sí |  |
| commentPollPatch | CommentPollPatch | No |  |

## Respuesta

Devuelve: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.patchPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPatch = CommentPollPatch(question = "What's your favorite language?", choices = @["Nim", "Python", "Rust"], allowMultipleChoices = false)
)

if response.isSome:
  let savedPoll = response.get()
  echo "Poll saved with id: ", savedPoll.id
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]