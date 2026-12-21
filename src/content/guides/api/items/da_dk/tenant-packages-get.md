[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Denne API bruger paginering, leveret via `skip`-query-parameteren. TenantPackages returneres i sider af `100`, sorteret efter `createdAt` og `id`.

Omkostningerne er baseret på antallet af returnerede tenant-pakker, med en pris på `1 credit per 10` returnerede tenant-pakker.

[inline-code-attrs-start title = 'TenantPackage cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Antallet af tenant-pakker der skal springes over til paginering. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Inkluderes ved fejl. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inkluderes ved fejl. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]