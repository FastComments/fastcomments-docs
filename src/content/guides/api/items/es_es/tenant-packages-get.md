[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API utiliza paginación, proporcionada por el parámetro de consulta `skip`. Los TenantPackages se devuelven en páginas de `100`, ordenados por `createdAt` e `id`.

El coste se basa en el número de paquetes de tenant devueltos, con un coste de `1 crédito por cada 10` paquetes de tenant devueltos.

[inline-code-attrs-start title = 'Ejemplo de cURL de TenantPackage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la petición TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** El número de paquetes de tenant a omitir para la paginación. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]