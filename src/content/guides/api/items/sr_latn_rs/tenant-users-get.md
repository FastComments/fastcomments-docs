[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API koristi paginaciju, koja se obezbeđuje putem `skip` query parametra. TenantUsers se vraćaju u stranicama od `100`, sortirani po `signUpDate`, `username` i `id`.

Cena se zasniva na broju vraćenih korisnika tenanta, i iznosi `1 kredit na 10` vraćenih korisnika tenanta.

[inline-code-attrs-start title = 'TenantUser cURL primer'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura TenantUser zahteva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Broj korisnika tenanta koje treba preskočiti radi paginacije. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura TenantUser odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju neuspeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Uključeno u slučaju neuspeha. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]