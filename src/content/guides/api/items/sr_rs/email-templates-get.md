[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Овај API користи пагинацију, која се обезбеђује путем query параметра `page`. EmailTemplate објекти се враћају у страницама од `100`, поредани по `createdAt`, а затим по `id`.

Трошак се заснива на броју враћених шаблона е-поште и износи `1 кредит на 10` враћених шаблона е-поште, са минимумом од `1`.

[inline-code-attrs-start title = 'EmailTemplate cURL пример'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate структура захтева'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Страница која се преузима, почевши од 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate структура одговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Укључено у случају неуспеха. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]