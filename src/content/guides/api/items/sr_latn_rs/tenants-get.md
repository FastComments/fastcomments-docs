[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API vraća tenant-e kojima upravlja vaš tenant.

Paginacija se vrši pomoću `skip` query parametra. Tenant-i se vraćaju po `100` po stranici, sortirani po `signUpDate` i `id`.

Cena se zasniva na broju vraćenih tenant-a, i iznosi `1 kredit na 10` vraćenih tenant-a.

[inline-code-attrs-start title = 'Primer Tenant cURL zahteva'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Možete definisati `meta` parametre na `Tenant` objektima i pretraživati tenant-e koji se poklapaju. Na primer, za ključ `someKey` i meta vrednost `some-value`, možemo
konstruisati JSON objekat sa ovim parom ključ/vrednost i zatim ga URI enkodirati kao query parametar za filtriranje:

[inline-code-attrs-start title = 'Primer Tenant pretrage po Meta cURL zahtevu'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Tenant zahteva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Broj tenant-a koje treba preskočiti za paginaciju. **/
    skip?: number
    /** Filtriranje po meta parametrima. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Tenant odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Uključeno pri neuspehu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Uključeno pri neuspehu. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]