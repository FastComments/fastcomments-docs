[api-resource-header-start name = 'SSOUser'; route = 'GET /api/v1/sso-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този маршрут връща SSO потребители на страници от `100`. Пагинацията се осигурява чрез параметъра `skip`. Потребителите са сортирани по техния `signUpDate` и `id`.

Цената се базира на броя върнати SSO потребители — `1 кредит на 30` върнати SSO потребители, с минимум `1`.

[inline-code-attrs-start title = 'Пример за SSOUsers с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/sso-users?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    users: SSOUser[]
}
[inline-code-end]