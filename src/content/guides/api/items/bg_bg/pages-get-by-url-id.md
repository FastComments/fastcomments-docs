[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Отделни страници могат да бъдат извлечени по съответния им `urlId`. Това може да е полезно за извличане на заглавия на страници или брой коментари.

За да получите броя на коментарите за много страници наведнъж, използвайте [bulk comment count endpoint](/guide-comment-count-widgets.html#comment-count-apis), който приема до 2,000 стойности `urlId` в едно извикване.

[inline-code-attrs-start title = 'Пример за cURL заявка на страница по URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката Page By URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора Page by URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Полезен съвет

Не забравяйте да кодирате стойности като `urlId` чрез URI кодиране.