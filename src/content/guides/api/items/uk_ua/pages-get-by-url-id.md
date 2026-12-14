[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Окремі сторінки можна отримати за відповідним `urlId`. Це може бути корисно для пошуку заголовків сторінок або кількості коментарів.

Щоб отримати кількість коментарів для багатьох сторінок одночасно, використовуйте [bulk comment count endpoint](/guide-comment-count-widgets.html#comment-count-apis), який приймає до 2 000 значень `urlId` в одному запиті.

[inline-code-attrs-start title = 'Приклад cURL-запиту сторінки за URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту сторінки за URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді сторінки за URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Корисна порада

Не забувайте виконувати URI-кодування значень, таких як `urlId`.