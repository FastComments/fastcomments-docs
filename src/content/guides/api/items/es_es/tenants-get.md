[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API devuelve los tenants gestionados por tu tenant.

La paginación se proporciona mediante el parámetro de consulta `skip`. Los tenants se devuelven en páginas de `100`, ordenados por `signUpDate` e `id`.

El coste se basa en el número de tenants devueltos, con un coste de `1 crédito por cada 10` tenants devueltos.

[inline-code-attrs-start title = 'Ejemplo de cURL de Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Puedes definir parámetros `meta` en los objetos `Tenant` y consultar los tenants que coincidan. Por ejemplo, para la clave `someKey` y el valor meta `some-value`, podemos
construir un objeto JSON con este par clave/valor y luego codificarlo en URI como parámetro de consulta para filtrar:

[inline-code-attrs-start title = 'Ejemplo de cURL de consulta de Tenant por Meta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la petición de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** El número de tenants a omitir para la paginación. **/
    skip?: number
    /** Filtrar por parámetros meta. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]