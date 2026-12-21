[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Los votos deben obtenerse mediante `urlId`.

El costo se basa en el número de votos devueltos, con un costo de `1 crédito por cada 1000` votos devueltos, con un mínimo de `1`.

### Tipos de Votos

Hay tres tipos de votos:

- Votos Autenticados, que se aplican al comentario correspondiente. Puede crearlos a través de esta API.
- Votos Autenticados, que están **pendientes** de verificación y, por lo tanto, aún no se han aplicado al comentario. Estos se crean cuando un usuario utiliza el mecanismo de *login to vote* de FastComments.com.
- Votos Anónimos, que se aplican al comentario correspondiente. Estos se crean junto con los comentarios anónimos.

Estos se devuelven en listas separadas en la API para reducir la confusión.

[inline-code-attrs-start title = 'Ejemplo de cURL de Votos'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Solicitud de Votos'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Respuesta de Votos'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Incluido en caso de fallo. **/
    reason?: string
    /** Votos autorizados y verificados, aplicados a sus comentarios correspondientes. **/
    appliedAuthorizedVotes: Vote[]
    /** Votos anónimos, aplicados a sus comentarios correspondientes. **/
    appliedAnonymousVotes: Vote[]
    /** Votos pendientes de verificación, aún no aplicados a sus comentarios correspondientes. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Notas sobre los Votos Anónimos

Tenga en cuenta que los votos anónimos creados a través de esta API aparecerán en la lista `appliedAuthorizedVotes`. Se consideran autorizados ya que fueron creados a través de la API con una clave de API.

La estructura `appliedAnonymousVotes` es para los votos creados sin un correo electrónico, clave de API, etc.