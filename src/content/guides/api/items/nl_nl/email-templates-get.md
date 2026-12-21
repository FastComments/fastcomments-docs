[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Deze API gebruikt paginering, aangeleverd via de `page` queryparameter. EmailTemplates worden geretourneerd in pagina's van `100`, gesorteerd op `createdAt` en vervolgens `id`.

De kosten zijn gebaseerd op het aantal geretourneerde e-mailsjablonen, met een kostprijs van `1 credit per 10` geretourneerde e-mailsjablonen, met een minimum van `1`.

[inline-code-attrs-start title = 'EmailTemplate cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate Verzoekstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** De op te halen pagina, beginnend bij 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate Antwoordstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij fout. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inbegrepen bij fout. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]