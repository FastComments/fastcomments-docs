[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Наразі ви можете отримати всі сторінки (або одну сторінку через `/by-url-id`), пов'язані з вашим обліковим записом. Якщо вам потрібніші деталізовані пошукові можливості, [зв'яжіться з нами](https://fastcomments.com/auth/my-account/help).

Вартість залежить від кількості повернутих сторінок — `1 кредит за 1000` повернутих сторінок, мінімум — `1`.

Цей ендпоінт повертає всі сторінки в одній відповіді, без пагінації. Якщо вам потрібні кількості коментарів для багатьох сторінок, наприклад, для відображення у списку статей, використовуйте натомість
[ендпоінт масового підрахунку коментарів](/guide-comment-count-widgets.html#comment-count-apis): він повертає кількості для до 2 000 значень `urlId` в одному виклику і не витрачає API-кредити.

[inline-code-attrs-start title = 'Приклад cURL для Pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Корисна порада

API `Comment` вимагає `urlId`. Ви можете спочатку викликати API `Pages`, щоб побачити, як виглядають доступні вам значення `urlId`.