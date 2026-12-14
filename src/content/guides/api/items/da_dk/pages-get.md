[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 10; api-resource-header-end]

Du kan i øjeblikket kun hente alle sider (eller en enkelt side via `/by-url-id`), der er knyttet til din konto. Hvis du ønsker mere finmasket søgning, så [kontakt os](https://fastcomments.com/auth/my-account/help).

Dette endpoint returnerer alle sider i ét svar, uden paginering. Hvis du har brug for kommentartællinger for mange sider, f.eks. for at vise dem på en artikelliste, så brug i stedet
[bulk comment count endpointet](/guide-comment-count-widgets.html#comment-count-apis): det returnerer tællingerne for op til 2.000 `urlId`-værdier i ét kald og bruger ingen API-credits.

[inline-code-attrs-start title = 'Pages cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Pages Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Pages Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Nyttigt tip

`Comment`-API'en kræver en `urlId`. Du kan først kalde `Pages`-API'en for at se, hvordan de `urlId`-værdier, du har adgang til, ser ud.