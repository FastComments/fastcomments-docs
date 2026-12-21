[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Busca as publicações de um feed, da mais recente para a mais antiga. A paginação é baseada em cursor: passe o `id` da última publicação recebida como
`afterId` para obter a próxima página.

Custa um crédito a cada dez publicações retornadas, com um mínimo de um crédito.

[inline-code-attrs-start title = 'Exemplo de cURL para FeedPost'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da requisição FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Retorna as publicações após este id de publicação. Omita para a primeira página. Falha com pagination-id-not-found quando não existe tal publicação. **/
    afterId?: string
    /** O padrão é 10. Máximo de 1000. **/
    limit?: number
    /** Retorna apenas publicações com estas tags. Repita o parâmetro para mais de uma tag. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da resposta FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Incluído em caso de falha. **/
    reason?: string
    /** Cada publicação tem um id em vez de _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]