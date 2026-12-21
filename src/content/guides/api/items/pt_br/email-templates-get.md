[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API usa paginação, fornecida pelo parâmetro de consulta `page`. Os EmailTemplates são retornados em páginas de `100`, ordenados por `createdAt` e depois por `id`.

O custo é baseado no número de templates de e-mail retornados, custando `1 crédito por 10` templates de e-mail retornados, com um mínimo de `1`.

[inline-code-attrs-start title = 'Exemplo de cURL para EmailTemplate'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição de EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** A página a ser buscada, começando em 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta de EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluído em caso de falha. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]