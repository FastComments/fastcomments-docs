[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Denne API returnerer tenants, som administreres af din tenant.

Paginering leveres via `skip`-query-parameteren. Tenants returneres i sider af `100`, sorteret efter `signUpDate` og `id`.

Omkostningen er baseret på antallet af returnerede tenants og koster `1 credit per 10` returnerede tenants.

[inline-code-attrs-start title = 'Tenant cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Du kan definere `meta`-parametre på `Tenant`-objekterne og forespørge efter matchende tenants. For eksempel, for nøglen `someKey` og meta-værdien `some-value`, kan vi
konstruere et JSON-objekt med dette nøgle/værdi-par og derefter URI-enkode det som en query-param til filtrering:

[inline-code-attrs-start title = 'Tenant Forespørgsel efter Meta cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Antallet af tenants, der skal springes over til paginering. **/
    skip?: number
    /** Filtrér efter meta-parametre. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Inkluderet ved fejl. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inkluderet ved fejl. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]