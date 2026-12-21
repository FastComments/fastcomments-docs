[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Deze API gebruikt paginering, aangeboden via de `skip` queryparameter. TenantUsers worden geretourneerd in pagina's van `100`, gesorteerd op `signUpDate`, `username` en `id`.

De kosten zijn gebaseerd op het aantal geretourneerde tenant users, met een prijs van `1 credit per 10` geretourneerde tenant users.

[inline-code-attrs-start title = 'TenantUser cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Het aantal tenant users dat moet worden overgeslagen voor paginering. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij fout. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inbegrepen bij fout. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]