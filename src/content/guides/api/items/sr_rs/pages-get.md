[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Тренутно можете преузети само све странице (или једну страницу преко `/by-url-id`) повезане са вашим налогом. Ако желите детаљнију претрагу, [контактирајте нас](https://fastcomments.com/auth/my-account/help).

Трошак се заснива на броју враћених страница и износи `1 кредит на 1000` враћених страница, са минимумом од `1`.

Овај endpoint враћа све странице у једном одговору, без пагинације. Ако вам требају бројеви коментара за много страница, на пример да их прикажете на листи чланака, користите
[endpoint за масовно бројање коментара](/guide-comment-count-widgets.html#comment-count-apis) уместо тога: он враћа бројеве за до 2.000 `urlId` вредности у једном позиву и не користи API кредите.

[inline-code-attrs-start title = 'Пример cURL захтева за странице'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева за странице'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за странице'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Корисни савет

`Comment` API захтева `urlId`. Можете прво позвати `Pages` API да видите како изгледају `urlId` вредности доступне вам.