[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta permite eliminar un único usuario SSO por su id.

Ten en cuenta que al cargar nuevamente el widget de comentarios con un payload para este usuario, simplemente se recreará el usuario de forma transparente.

Es posible eliminar los comentarios del usuario mediante el parámetro de consulta `deleteComments`. Ten en cuenta que si este es true:

1. Todos los comentarios del usuario se eliminarán en vivo.
2. Todos los comentarios __hijos__ (ahora huérfanos) se eliminarán o anonimizarán según la configuración de página asociada a cada comentario. Por ejemplo, si el modo de eliminación de hilo es "anonymize", las respuestas permanecerán y los comentarios del usuario se anonimizarán. Esto solo aplica cuando `commentDeleteMode` es `Remove` (el valor por defecto).
3. El `creditsCost` pasa a ser `2`.

### Comentarios Anonimizados

Puedes conservar los comentarios del usuario pero simplemente anonimizarlos estableciendo `commentDeleteMode=1`.

Si los comentarios del usuario se anonimizan, los siguientes valores se establecen en null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` y `isDeletedUser` se establecen en `true`.

Al renderizar, el widget de comentarios usará `DELETED_USER_PLACEHOLDER` (por defecto: "[deleted]") para el nombre del usuario y `DELETED_CONTENT_PLACEHOLDER` para el comentario. Estos pueden personalizarse a través de la UI de Personalización del Widget.

### Ejemplos

[inline-code-attrs-start title = 'Ejemplo cURL de eliminación de SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud de eliminación de SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de eliminación de SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]