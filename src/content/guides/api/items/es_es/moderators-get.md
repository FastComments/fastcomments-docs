[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API utiliza paginación, proporcionada por el parámetro de consulta `skip`. Los moderadores se devuelven en páginas de `100`, ordenados por `createdAt` e `id`.

El costo se basa en el número de moderadores devueltos, con un costo de `1 crédito por cada 10` moderadores devueltos.

[inline-code-attrs-start title = 'Ejemplo de cURL de moderadores'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud de moderadores'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** El número de moderadores a omitir para la paginación. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de moderadores'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]