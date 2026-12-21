[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API използва пагинация, предоставена чрез параметъра `page` на заявката. EmailTemplate обектите се връщат на страници от `100`, подредени по `createdAt` и след това по `id`.

Цената се базира на броя на върнатите имейл шаблони — `1 кредит на 10` върнати имейл шаблона, с минимум `1`.

[inline-code-attrs-start title = 'Пример за EmailTemplate с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Страницата за извличане, започвайки от 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]