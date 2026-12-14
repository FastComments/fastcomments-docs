[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Individuele pagina's kunnen worden opgehaald via hun bijbehorende `urlId`. Dit kan nuttig zijn voor het opzoeken van paginatitels of aantallen reacties.

Om reactieaantallen voor veel pagina's tegelijk op te halen, gebruik je de [bulk endpoint voor reactieaantallen](/guide-comment-count-widgets.html#comment-count-apis), die tot 2.000 `urlId`-waarden in één aanroep accepteert.

[inline-code-attrs-start title = 'Pagina via URL ID cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Pagina Via URL ID Aanvraagstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Pagina via URL ID Antwoordstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Handige Tip

Vergeet niet waarden zoals de `urlId` te URI-encoderen.