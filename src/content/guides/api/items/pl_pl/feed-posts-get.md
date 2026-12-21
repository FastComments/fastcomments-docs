[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Pobiera wpisy z feedu, od najnowszych. Paginacja oparta jest na kursorze: przekaż `id` ostatniego otrzymanego wpisu jako
`afterId`, aby pobrać kolejną stronę.

Kosztuje jeden kredyt za każde dziesięć zwróconych wpisów, z minimum jednego kredytu.

[inline-code-attrs-start title = 'Przykład cURL dla FeedPost'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Zwróć wpisy po tym identyfikatorze wpisu. Pomiń dla pierwszej strony. Zwraca błąd pagination-id-not-found, gdy taki wpis nie istnieje. **/
    afterId?: string
    /** Domyślnie 10. Maksimum 1000. **/
    limit?: number
    /** Zwróć tylko wpisy z tymi tagami. Powtórz parametr dla więcej niż jednego tagu. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Dołączane w przypadku błędu. **/
    reason?: string
    /** Każdy wpis ma pole id zamiast _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]