[api-resource-header-start name = 'TenantDailyUsage'; route = 'GET /api/v1/tenant-daily-usage'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta permite buscar el uso de un tenant por año, mes y día. Se pueden devolver hasta 365 objetos, y el costo es de 1 crédito de API por cada 10 objetos.

Los objetos de respuesta se ordenan por la fecha en que fueron creados (los más antiguos primero).

[inline-code-attrs-start title = 'Ejemplo de búsqueda cURL de TenantDailyUsage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-daily-usage?tenantId=demo&API_KEY=DEMO_API_SECRET&yearNumber=2022&monthNumber=2&dayNumber=10'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la petición TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageQueryParams {
    tenantId: string
    API_KEY: string
    /** Basado en UTC. **/
    yearNumber?: number
    /** Base cero. Basado en UTC. **/
    monthNumber?: number
    /** Base uno. Basado en UTC. **/
    dayNumber?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found'
    /** Incluido en caso de fallo. **/
    reason?: string
    tenantDailyUsages: TenantDailyUsage[]
}
[inline-code-end]