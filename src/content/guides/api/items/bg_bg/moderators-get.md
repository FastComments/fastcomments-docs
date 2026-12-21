[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API използва пагинация, предоставена чрез параметъра `skip` на заявката. Модераторите се връщат на страници по `100`, подредени по `createdAt` и `id`.

Цената се базира на броя върнати модератори — `1 кредит на 10` върнати модератора.

[inline-code-attrs-start title = 'Пример за Moderator с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката за модератори'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Брой модератори за пропускане при пагинация. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за модератори'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]