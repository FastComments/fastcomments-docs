[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API използва пагинация, предоставена чрез query параметъра `skip`. TenantPackage обектите се връщат на страници по `100`, подредени по `createdAt` и `id`.

Цената се базира на броя върнати tenant пакети — `1 кредит на 10` върнати tenant пакета.

[inline-code-attrs-start title = 'Пример за TenantPackage cURL заявка'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Броят tenant пакети, които да бъдат пропуснати за пагинация. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]