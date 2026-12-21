[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Этот API использует пагинацию, предоставляемую параметром запроса `page`. EmailTemplates возвращаются страницами по `100`, отсортированные по `createdAt`, а затем по `id`.

Стоимость зависит от количества возвращённых шаблонов писем: `1 кредит за 10` возвращённых шаблонов, минимум `1`.

[inline-code-attrs-start title = 'Пример cURL для EmailTemplate'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Страница для получения, начиная с 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Включается при ошибке. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включается при ошибке. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]