[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API използва пагинация, предоставена чрез query параметъра `skip`. TenantUser обектите се връщат на страници от `100`, подредени по `signUpDate`, `username` и `id`.

Цената се базира на броя върнати потребители на наемателя (tenant users) — `1 кредит на 10` върнати потребители.

[inline-code-attrs-start title = 'Пример за TenantUser cURL заявка'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на TenantUser заявката'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Броят потребители на наемателя, които да бъдат пропуснати за пагинация. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на TenantUser отговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]