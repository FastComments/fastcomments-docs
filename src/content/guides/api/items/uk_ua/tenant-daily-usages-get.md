[api-resource-header-start name = 'TenantDailyUsage'; route = 'GET /api/v1/tenant-daily-usage'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей маршрут дозволяє шукати дані про використання орендаря за роком, місяцем і днем. Може бути повернуто до 365 об'єктів, а вартість становить 1 кредит API за кожні 10 об'єктів.

Об'єкти відповіді сортуються за датою створення (спочатку найстаріші).

[inline-code-attrs-start title = 'Приклад cURL-запиту пошуку TenantDailyUsage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-daily-usage?tenantId=demo&API_KEY=DEMO_API_SECRET&yearNumber=2022&monthNumber=2&dayNumber=10'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageQueryParams {
    tenantId: string
    API_KEY: string
    /** За UTC. **/
    yearNumber?: number
    /** Нумерація з нуля. За UTC. **/
    monthNumber?: number
    /** Нумерація з одиниці. За UTC. **/
    dayNumber?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found'
    /** Включається у разі помилки. **/
    reason?: string
    tenantDailyUsages: TenantDailyUsage[]
}
[inline-code-end]