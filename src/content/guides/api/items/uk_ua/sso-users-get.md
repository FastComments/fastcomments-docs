[api-resource-header-start name = 'SSOUser'; route = 'GET /api/v1/sso-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей маршрут повертає SSO-користувачів сторінками по `100`. Пагінація здійснюється за допомогою параметра `skip`. Користувачі сортуються за `signUpDate` та `id`.

Вартість залежить від кількості повернутих SSO-користувачів: `1 кредит за 30` повернутих SSO-користувачів, мінімум — `1`.

[inline-code-attrs-start title = 'Приклад cURL-запиту SSOUsers'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/sso-users?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Додається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Додається у разі помилки. **/
    reason?: string
    users: SSOUser[]
}
[inline-code-end]