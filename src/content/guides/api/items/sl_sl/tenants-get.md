[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta API vrne najemnike (tenants), ki jih upravlja vaš najemnik.

Stranitev omogoča parameter poizvedbe `skip`. Najemniki so vrnjeni v straneh po `100`, razvrščeni po `signUpDate` in `id`.

Stroški temeljijo na številu vrnjenih najemnikov, in sicer `1 kredit na 10` vrnjenih najemnikov.

[inline-code-attrs-start title = 'Primer cURL za Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Na objektih `Tenant` lahko definirate parametre `meta` in poizvedujete po ujemajočih najemnikih. Na primer, za ključ `someKey` in meta vrednost `some-value` lahko
sestavimo JSON objekt s tem parom ključ/vrednost in ga nato URI kodiramo kot parameter poizvedbe za filtriranje:

[inline-code-attrs-start title = 'Primer cURL poizvedbe Tenant po meta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Število najemnikov, ki jih preskočimo za straničenje. **/
    skip?: number
    /** Filtriranje po meta parametrih. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Vključeno ob napaki. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Vključeno ob napaki. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]