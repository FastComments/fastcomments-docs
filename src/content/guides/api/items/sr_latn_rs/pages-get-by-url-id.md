[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Pojedinačne stranice mogu se dobiti preko odgovarajućeg `urlId`. Ovo može biti korisno za pronalaženje naslova stranica ili broja komentara.

Da biste dobili broj komentara za više stranica odjednom, koristite [bulk endpoint za brojanje komentara](/guide-comment-count-widgets.html#comment-count-apis), koji prima do 2.000 `urlId` vrednosti u jednom pozivu.

[inline-code-attrs-start title = 'Primer cURL zahteva za stranicu po URL ID-u'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteva za stranicu po URL ID-u'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Koristan savet

Ne zaboravite da URI enkodirate vrednosti poput `urlId`.