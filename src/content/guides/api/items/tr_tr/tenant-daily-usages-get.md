[api-resource-header-start name = 'TenantDailyUsage'; route = 'GET /api/v1/tenant-daily-usage'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu rota, bir kiracının (tenant) kullanımını yıl, ay ve güne göre aramayı sağlar. En fazla 365 nesne döndürülebilir ve maliyet her 10 nesne için 1 api kredisidir.

Yanıt nesneleri, oluşturuldukları tarihe göre sıralanır (en eskisi önce).

[inline-code-attrs-start title = 'TenantDailyUsage Arama cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-daily-usage?tenantId=demo&API_KEY=DEMO_API_SECRET&yearNumber=2022&monthNumber=2&dayNumber=10'
[inline-code-end]

[inline-code-attrs-start title = 'TenantDailyUsage İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageQueryParams {
    tenantId: string
    API_KEY: string
    /** UTC esas alınır. **/
    yearNumber?: number
    /** Sıfır tabanlıdır. UTC esas alınır. **/
    monthNumber?: number
    /** Bir tabanlıdır. UTC esas alınır. **/
    dayNumber?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantDailyUsage Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    tenantDailyUsages: TenantDailyUsage[]
}
[inline-code-end]