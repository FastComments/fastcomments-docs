[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Pojedinačne stranice mogu se dohvatiti pomoću njihovog odgovarajućeg `urlId`. To može biti korisno za traženje naslova stranica ili broja komentara.

Za dobivanje broja komentara za više stranica odjednom, koristite [bulk comment count endpoint](/guide-comment-count-widgets.html#comment-count-apis), koji prima do 2.000 vrijednosti `urlId` u jednom pozivu.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za stranicu po URL ID-u'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtjeva za stranicu po URL ID-u'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za stranicu po URL ID-u'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Korisni savjet

Ne zaboravite URI kodirati vrijednosti poput `urlId`.