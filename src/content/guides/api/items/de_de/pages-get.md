[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Sie können derzeit nur alle Seiten (oder eine einzelne Seite über `/by-url-id`) abrufen, die mit Ihrem Konto verknüpft sind. Wenn Sie eine detailliertere Suche wünschen, [kontaktieren Sie uns](https://fastcomments.com/auth/my-account/help).

Die Kosten basieren auf der Anzahl der zurückgegebenen Seiten, mit `1 Credit pro 1000` zurückgegebenen Seiten und einem Minimum von `1`.

Dieser Endpunkt gibt jede Seite in einer einzigen Antwort zurück, ohne Paginierung. Wenn Sie Kommentaranzahlen für viele Seiten benötigen, um sie beispielsweise in einer Artikelliste anzuzeigen, verwenden Sie stattdessen den
[Bulk-Kommentaranzahl-Endpunkt](/guide-comment-count-widgets.html#comment-count-apis): Er gibt die Anzahl für bis zu 2.000 `urlId`-Werte in einem einzigen Aufruf zurück und verbraucht keine API-Credits.

[inline-code-attrs-start title = 'Seiten cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Seiten Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Seiten Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Hilfreicher Tipp

Die `Comment`-API benötigt eine `urlId`. Sie können zuerst die `Pages`-API aufrufen, um zu sehen, wie die Ihnen zur Verfügung stehenden `urlId`-Werte
aussehen.