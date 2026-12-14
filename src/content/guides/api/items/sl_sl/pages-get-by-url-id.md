[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Posamezne strani je mogoče pridobiti prek njihovega ustreznega `urlId`. To je lahko uporabno za iskanje naslovov strani ali števila komentarjev.

Za pridobitev števila komentarjev za več strani hkrati uporabite [končno točko za množično štetje komentarjev](/guide-comment-count-widgets.html#comment-count-apis), ki sprejme do 2.000 vrednosti `urlId` v enem klicu.

[inline-code-attrs-start title = 'Primer cURL zahtevka za stran po URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtevka za stran po URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za stran po URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Uporaben nasvet

Ne pozabite URI kodirati vrednosti, kot je `urlId`.