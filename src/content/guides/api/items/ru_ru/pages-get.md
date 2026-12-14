[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 10; api-resource-header-end]

В настоящее время вы можете получить только все страницы (или одну страницу через `/by-url-id`), связанные с вашим аккаунтом. Если вам нужен более гибкий поиск, [свяжитесь с нами](https://fastcomments.com/auth/my-account/help).

Этот эндпоинт возвращает все страницы в одном ответе, без пагинации. Если вам нужны количества комментариев для многих страниц, например, для отображения их в списке статей, используйте вместо этого
[эндпоинт массового подсчёта комментариев](/guide-comment-count-widgets.html#comment-count-apis): он возвращает количества для до 2 000 значений `urlId` за один вызов и не расходует API-кредиты.

[inline-code-attrs-start title = 'Пример запроса страниц через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса страниц'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа страниц'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Полезный совет

API `Comment` требует `urlId`. Вы можете сначала вызвать API `Pages`, чтобы посмотреть, как выглядят доступные вам значения `urlId`.