[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Obtiene las publicaciones de un feed, las más recientes primero. La paginación se basa en cursores: pasa el `id` de la última publicación recibida como
`afterId` para obtener la siguiente página.

Cuesta un crédito por cada diez publicaciones devueltas, con un mínimo de un crédito.

[inline-code-attrs-start title = 'Ejemplo de cURL de FeedPost'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Devuelve las publicaciones posteriores a este id de publicación. Omítelo para la primera página. Falla con pagination-id-not-found cuando no existe tal publicación. **/
    afterId?: string
    /** Por defecto 10. Máximo 1000. **/
    limit?: number
    /** Devuelve solo las publicaciones con estas etiquetas. Repite el parámetro para más de una etiqueta. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Incluido en caso de fallo. **/
    reason?: string
    /** Cada publicación tiene un id en lugar de _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]