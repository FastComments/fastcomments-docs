[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API використовує пагінацію, що надається параметром запиту `page`. EmailTemplates повертаються сторінками по `100`, відсортованими за `createdAt`, а потім за `id`.

Вартість залежить від кількості повернутих шаблонів електронних листів — `1 кредит за 10` повернутих шаблонів, з мінімумом `1`.

[inline-code-attrs-start title = 'Приклад cURL для EmailTemplate'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Сторінка для отримання, починаючи з 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включається у разі помилки. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]