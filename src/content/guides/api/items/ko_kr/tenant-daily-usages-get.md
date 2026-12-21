[api-resource-header-start name = 'TenantDailyUsage'; route = 'GET /api/v1/tenant-daily-usage'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 라우트는 연도, 월, 일별로 테넌트의 사용량을 검색할 수 있습니다. 최대 365개의 객체를 반환할 수 있으며, 비용은 10개 객체당 API 크레딧 1개입니다.

응답 객체는 생성 날짜순(가장 오래된 것부터)으로 정렬됩니다.

[inline-code-attrs-start title = 'TenantDailyUsage 검색 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-daily-usage?tenantId=demo&API_KEY=DEMO_API_SECRET&yearNumber=2022&monthNumber=2&dayNumber=10'
[inline-code-end]

[inline-code-attrs-start title = 'TenantDailyUsage 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageQueryParams {
    tenantId: string
    API_KEY: string
    /** UTC 기준. **/
    yearNumber?: number
    /** 0부터 시작. UTC 기준. **/
    monthNumber?: number
    /** 1부터 시작. UTC 기준. **/
    dayNumber?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantDailyUsage 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됨. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found'
    /** 실패 시 포함됨. **/
    reason?: string
    tenantDailyUsages: TenantDailyUsage[]
}
[inline-code-end]