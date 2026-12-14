[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Einzelne Seiten können über ihre entsprechende `urlId` abgerufen werden. Dies kann nützlich sein, um Seitentitel oder Kommentaranzahlen nachzuschlagen.

Um Kommentaranzahlen für viele Seiten auf einmal zu erhalten, verwenden Sie den [Bulk-Kommentaranzahl-Endpunkt](/guide-comment-count-widgets.html#comment-count-apis), der bis zu 2.000 `urlId`-Werte in einem einzigen Aufruf entgegennimmt.

[inline-code-attrs-start title = 'Page nach URL ID cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Page nach URL ID Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Page nach URL ID Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Hilfreicher Tipp

Denken Sie daran, Werte wie die `urlId` URI-zu-kodieren.