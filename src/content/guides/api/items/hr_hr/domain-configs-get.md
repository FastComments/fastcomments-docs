[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/domain-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API omogućuje dohvaćanje svih `DomainConfig` objekata za najmoprimca (tenant).

Trošak se temelji na broju vraćenih konfiguracija domena, i iznosi `1 kredit na 1000` vraćenih konfiguracija domena, s minimumom od `1`.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za DomainConfig GET'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/domain-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura DomainConfig GET zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface GetDomainConfigsRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura DomainConfig GET odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface GetDomainConfigsResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju neuspjeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Uključeno u slučaju neuspjeha. **/
    reason?: string
    /** Konfiguracije! **/
    configurations: DomainConfig[] | null
}
[inline-code-end]