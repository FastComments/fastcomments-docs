[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Denne API bruger paginering, som leveres via `skip` query-parameteren. TenantUsers returneres i sider på `100`, sorteret efter `signUpDate`, `username` og `id`.

Omkostningerne er baseret på antallet af returnerede tenant-brugere og koster `1 credit per 10` returnerede tenant-brugere.

[inline-code-attrs-start title = 'TenantUser cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Antallet af tenant-brugere, der skal springes over til paginering. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Inkluderes ved fejl. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inkluderes ved fejl. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]