[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Poszczególne strony można pobrać za pomocą odpowiadającego im `urlId`. Może to być przydatne do wyszukiwania tytułów stron lub liczby komentarzy.

Aby uzyskać liczbę komentarzy dla wielu stron jednocześnie, użyj [endpointu zbiorczego zliczania komentarzy](/guide-comment-count-widgets.html#comment-count-apis), który przyjmuje do 2 000 wartości `urlId` w jednym wywołaniu.

[inline-code-attrs-start title = 'Przykład cURL strony po URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania strony po URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi strony po URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Przydatna wskazówka

Pamiętaj o kodowaniu URI wartości takich jak `urlId`.