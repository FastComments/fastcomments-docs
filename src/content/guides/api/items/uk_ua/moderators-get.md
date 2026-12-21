[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API використовує пагінацію, що надається параметром запиту `skip`. Модератори повертаються сторінками по `100`, впорядковані за `createdAt` та `id`.

Вартість залежить від кількості повернутих модераторів — `1 кредит за 10` модераторів.

[inline-code-attrs-start title = 'Приклад cURL для модераторів'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту модераторів'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Кількість модераторів, які слід пропустити для пагінації. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді модераторів'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** Включається у разі невдачі. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включається у разі невдачі. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]