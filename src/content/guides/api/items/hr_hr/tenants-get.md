[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API vraća stanare (tenants) kojima upravlja vaš tenant.

Paginacija se omogućuje putem `skip` query parametra. Stanari se vraćaju u stranicama od `100`, sortirani po `signUpDate` i `id`.

Trošak se temelji na broju vraćenih stanara, i iznosi `1 kredit na 10` vraćenih stanara.

[inline-code-attrs-start title = 'Primjer Tenant cURL zahtjeva'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Možete definirati `meta` parametre na `Tenant` objektima i pretraživati odgovarajuće stanare. Na primjer, za ključ `someKey` i meta vrijednost `some-value`, možemo
konstruirati JSON objekt s ovim parom ključ/vrijednost i zatim ga URI kodirati kao query parametar za filtriranje:

[inline-code-attrs-start title = 'Primjer Tenant upita po Meta cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Tenant zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Broj stanara koje treba preskočiti za paginaciju. **/
    skip?: number
    /** Filtriranje po meta parametrima. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Tenant odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju neuspjeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Uključeno u slučaju neuspjeha. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]