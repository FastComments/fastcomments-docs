[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Појединачне странице могу се преузети према њиховом одговарајућем `urlId`. Ово може бити корисно за тражење наслова страница или броја коментара.

Да бисте добили бројеве коментара за више страница одједном, користите [endpoint за масовни бројач коментара](/guide-comment-count-widgets.html#comment-count-apis), који прихвата до 2.000 `urlId` вредности у једном позиву.

[inline-code-attrs-start title = 'Пример cURL захтева за страницу по URL ID-у'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева за страницу по URL ID-у'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за страницу по URL ID-у'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Корисни савет

Не заборавите да URI-енкодира вредности као што је `urlId`.