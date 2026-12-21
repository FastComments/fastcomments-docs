[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Je kunt momenteel alleen alle pagina's (of een enkele pagina via `/by-url-id`) die aan je account gekoppeld zijn ophalen. Als je meer fijnmazig zoeken wilt, [neem dan contact met ons op](https://fastcomments.com/auth/my-account/help).

De kosten zijn gebaseerd op het aantal geretourneerde pagina's, met een prijs van `1 credit per 1000` geretourneerde pagina's, met een minimum van `1`.

Dit endpoint retourneert elke pagina in één antwoord, zonder paginering. Als je commentaartellingen voor veel pagina's nodig hebt, bijvoorbeeld om ze weer te geven in een artikellijst, gebruik dan in plaats daarvan het
[bulk comment count endpoint](/guide-comment-count-widgets.html#comment-count-apis): het retourneert de tellingen voor maximaal 2.000 `urlId`-waarden in één aanroep en gebruikt geen API-credits.

[inline-code-attrs-start title = 'Pagina\'s cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Pagina\'s Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Pagina\'s Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Handige Tip

De `Comment` API vereist een `urlId`. Je kunt eerst de `Pages` API aanroepen om te zien hoe de `urlId`-waarden die voor je beschikbaar zijn eruitzien.