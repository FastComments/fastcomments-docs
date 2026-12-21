[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API usa paginação, fornecida pelo parâmetro de consulta `skip`. Os TenantUsers são retornados em páginas de `100`, ordenados por `signUpDate`, `username` e `id`.

O custo é baseado no número de usuários do tenant retornados, custando `1 crédito por 10` usuários do tenant retornados.

[inline-code-attrs-start title = 'Exemplo de cURL para TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** O número de usuários do tenant a pular para paginação. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluído em caso de falha. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]