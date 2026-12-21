[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API utiliza paginación, proporcionada por el parámetro de consulta `skip`. Los TenantUsers se devuelven en páginas de `100`, ordenados por `signUpDate`, `username` e `id`.

El costo se basa en el número de usuarios de tenant devueltos, con un costo de `1 crédito por cada 10` usuarios de tenant devueltos.

[inline-code-attrs-start title = 'Ejemplo de cURL de TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Solicitud de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** El número de usuarios de tenant a omitir para la paginación. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Respuesta de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]