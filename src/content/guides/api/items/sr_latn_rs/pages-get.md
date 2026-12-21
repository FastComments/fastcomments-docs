[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Trenutno možete da preuzmete samo sve stranice (ili jednu stranicu putem `/by-url-id`) povezane sa vašim nalogom. Ako želite detaljniju pretragu, [kontaktirajte nas](https://fastcomments.com/auth/my-account/help).

Cena se zasniva na broju vraćenih stranica, i iznosi `1 kredit na 1000` vraćenih stranica, sa minimumom od `1`.

Ovaj endpoint vraća sve stranice u jednom odgovoru, bez paginacije. Ako vam trebaju brojevi komentara za mnogo stranica, na primer da ih prikažete na listi članaka, koristite
[endpoint za masovno prebrojavanje komentara](/guide-comment-count-widgets.html#comment-count-apis) umesto toga: on vraća brojeve za do 2.000 `urlId` vrednosti u jednom pozivu i ne koristi API kredite.

[inline-code-attrs-start title = 'Primer cURL zahteva za stranice'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteva za stranice'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Koristan savet

`Comment` API zahteva `urlId`. Prvo možete pozvati `Pages` API da vidite kako izgledaju `urlId` vrednosti
koje su vam dostupne.