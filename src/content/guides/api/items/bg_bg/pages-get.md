[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

В момента можете да извлечете само всички страници (или една страница чрез `/by-url-id`), свързани с вашия акаунт. Ако желаете по-детайлно търсене, [свържете се с нас](https://fastcomments.com/auth/my-account/help).

Цената се базира на броя върнати страници — `1 кредит на 1000` върнати страници, с минимум `1`.

Този endpoint връща всички страници в един отговор, без странициране. Ако имате нужда от брой коментари за много страници, например за показване в списък със статии, използвайте вместо това
[endpoint за групово броене на коментари](/guide-comment-count-widgets.html#comment-count-apis): той връща броячите за до 2,000 `urlId` стойности в едно извикване и не използва API кредити.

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
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Полезен съвет

API-то за `Comment` изисква `urlId`. Можете първо да извикате API-то за `Pages`, за да видите как изглеждат наличните за вас `urlId` стойности.