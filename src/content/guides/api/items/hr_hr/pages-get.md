[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Trenutno možete dohvatiti samo sve stranice (ili jednu stranicu putem `/by-url-id`) povezane s vašim računom. Ako želite detaljniju pretragu, [kontaktirajte nas](https://fastcomments.com/auth/my-account/help).

Trošak se temelji na broju vraćenih stranica, košta `1 kredit na 1000` vraćenih stranica, s minimumom od `1`.

Ovaj endpoint vraća sve stranice u jednom odgovoru, bez paginacije. Ako trebate broj komentara za mnoge stranice, na primjer za prikaz na popisu članaka, umjesto toga koristite
[endpoint za masovno brojanje komentara](/guide-comment-count-widgets.html#comment-count-apis): on vraća brojeve za do 2,000 `urlId` vrijednosti u jednom pozivu i ne koristi API kredite.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za stranice'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtjeva za stranice'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za stranice'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Korisni savjet

API `Comment` zahtijeva `urlId`. Prvo možete pozvati API `Pages`, da vidite kako izgledaju `urlId` vrijednosti dostupne vama.