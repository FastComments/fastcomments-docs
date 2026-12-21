[api-resource-header-start name = 'TenantDailyUsage'; route = 'GET /api/v1/tenant-daily-usage'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このルートは、テナントの利用状況を年、月、日で検索できます。最大365件のオブジェクトを返すことができ、コストは10オブジェクトあたり1 APIクレジットです。

レスポンスオブジェクトは作成日順（古いものが先）にソートされます。

[inline-code-attrs-start title = 'TenantDailyUsage 検索 cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-daily-usage?tenantId=demo&API_KEY=DEMO_API_SECRET&yearNumber=2022&monthNumber=2&dayNumber=10'
[inline-code-end]

[inline-code-attrs-start title = 'TenantDailyUsage リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageQueryParams {
    tenantId: string
    API_KEY: string
    /** UTCに基づきます。 **/
    yearNumber?: number
    /** ゼロ始まり。UTCに基づきます。 **/
    monthNumber?: number
    /** 1始まり。UTCに基づきます。 **/
    dayNumber?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantDailyUsage レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found'
    /** 失敗時に含まれます。 **/
    reason?: string
    tenantDailyUsages: TenantDailyUsage[]
}
[inline-code-end]