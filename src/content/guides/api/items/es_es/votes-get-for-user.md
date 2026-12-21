[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Permite obtener los votos dejados por un usuario en un `urlId` determinado. Recibe un `userId` que puede ser cualquier usuario de FastComments.com o `SSO User`.

El costo se basa en el número de votos devueltos, con un costo de `1 crédito por cada 1000` votos devueltos, con un mínimo de `1`.

Esto es útil si quieres mostrar si un usuario ha votado en un comentario. Al obtener los comentarios, simplemente llama a esta API al mismo tiempo para el usuario con el mismo `urlId`.

Si estás usando votación anónima, entonces deberás pasar `anonUserId` en su lugar.

[inline-code-attrs-start title = 'Ejemplo de cURL de votos por usuario'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Ejemplo de cURL de votos para usuario anónimo'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Ten en cuenta que los votos anónimos aparecerán en la lista `appliedAuthorizedVotes`. Se consideran autorizados ya que fueron creados a través de la API con una clave de API.

[inline-code-attrs-start title = 'Estructura de la solicitud de votos por usuario'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de votos por usuario'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Incluido en caso de fallo. **/
    reason?: string
    /** Votos autorizados y verificados, aplicados a sus comentarios correspondientes. **/
    appliedAuthorizedVotes: Vote[]
    /** Votos pendientes de verificación, aún no aplicados a sus comentarios correspondientes. **/
    pendingVotes: Vote[]
}
[inline-code-end]