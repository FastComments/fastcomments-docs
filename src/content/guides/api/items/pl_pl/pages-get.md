[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Obecnie możesz pobrać tylko wszystkie strony (lub pojedynczą stronę przez `/by-url-id`) powiązane z Twoim kontem. Jeśli potrzebujesz bardziej szczegółowego wyszukiwania, [skontaktuj się z nami](https://fastcomments.com/auth/my-account/help).

Koszt zależy od liczby zwróconych stron i wynosi `1 kredyt za każde 1000` zwróconych stron, z minimum `1`.

Ten endpoint zwraca wszystkie strony w jednej odpowiedzi, bez paginacji. Jeśli potrzebujesz liczby komentarzy dla wielu stron, na przykład aby wyświetlić je na liście artykułów, użyj zamiast tego
[endpointu zbiorczego liczenia komentarzy](/guide-comment-count-widgets.html#comment-count-apis): zwraca on liczby dla maksymalnie 2 000 wartości `urlId` w jednym wywołaniu i nie zużywa kredytów API.

[inline-code-attrs-start title = 'Przykład cURL dla stron'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Przydatna wskazówka

API `Comment` wymaga `urlId`. Możesz najpierw wywołać API `Pages`, aby zobaczyć, jak wyglądają dostępne dla Ciebie wartości `urlId`.