[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 10; api-resource-header-end]

В момента можете да извлечете само всички страници (или една страница чрез `/by-url-id`), свързани с вашия акаунт. Ако желаете по-детайлно търсене, [свържете се с нас](https://fastcomments.com/auth/my-account/help).

Този endpoint връща всички страници в един отговор, без странициране. Ако имате нужда от брой коментари за много страници, например за показването им в списък със статии, използвайте
[bulk comment count endpoint](/guide-comment-count-widgets.html#comment-count-apis) вместо това: той връща бройките за до 2,000 `urlId` стойности в едно извикване и не използва API кредити.

[inline-code-attrs-start title = 'Пример за страници с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката за страници'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за страници'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Полезен съвет

API-то за `Comment` изисква `urlId`. Можете първо да извикате API-то за `Pages`, за да видите как изглеждат наличните за вас `urlId` стойности.