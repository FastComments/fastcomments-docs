[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API връща наематели (tenants), които се управляват от вашия наемател.

Пагинацията се осигурява чрез параметъра на заявката `skip`. Наемателите се връщат на страници по `100`, подредени по `signUpDate` и `id`.

Цената се базира на броя върнати наематели — `1 кредит на 10` върнати наематели.

[inline-code-attrs-start title = 'Пример за Tenant с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Можете да дефинирате `meta` параметри на обектите `Tenant` и да търсите съответстващи наематели. Например, за ключа `someKey` и meta стойността `some-value`, можем
да конструираме JSON обект с тази двойка ключ/стойност и след това да го URI кодираме като параметър на заявката за филтриране:

[inline-code-attrs-start title = 'Пример за заявка на Tenant по Meta с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Броят наематели, които да се пропуснат за пагинация. **/
    skip?: number
    /** Филтриране по meta параметри. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]