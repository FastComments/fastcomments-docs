[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 10; api-resource-header-end]

Trenutno možete dohvatiti samo sve stranice (ili jednu stranicu putem `/by-url-id`) povezane s vašim računom. Ako želite detaljnije pretraživanje, [kontaktirajte nas](https://fastcomments.com/auth/my-account/help).

Ovaj endpoint vraća sve stranice u jednom odgovoru, bez paginacije. Ako trebate broj komentara za mnoge stranice, na primjer za prikaz na popisu članaka, koristite
[endpoint za masovno brojanje komentara](/guide-comment-count-widgets.html#comment-count-apis) umjesto toga: on vraća brojeve za do 2,000 `urlId` vrijednosti u jednom pozivu i ne koristi API kredite.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za Pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Pages zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Pages odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Koristan savjet

`Comment` API zahtijeva `urlId`. Prvo možete pozvati `Pages` API da vidite kako izgledaju `urlId` vrijednosti dostupne vama.