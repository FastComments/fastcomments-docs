[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Trenutno lahko pridobite samo vse strani (ali eno stran prek `/by-url-id`), povezane z vašim računom. Če želite bolj podrobno iskanje, [stopite v stik z nami](https://fastcomments.com/auth/my-account/help).

Stroški temeljijo na številu vrnjenih strani, in sicer `1 kredit na 1000` vrnjenih strani, z minimalno vrednostjo `1`.

Ta končna točka vrne vse strani v enem odgovoru, brez paginacije. Če potrebujete števila komentarjev za veliko strani, na primer za prikaz na seznamu člankov, namesto tega uporabite
[končno točko za množično štetje komentarjev](/guide-comment-count-widgets.html#comment-count-apis): vrne števila za do 2.000 vrednosti `urlId` v enem klicu in ne porabi API kreditov.

[inline-code-attrs-start title = 'Primer cURL za strani'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Koristen nasvet

API `Comment` zahteva `urlId`. Najprej lahko pokličete API `Pages`, da vidite, kako izgledajo vrednosti `urlId`, ki so na voljo vam.