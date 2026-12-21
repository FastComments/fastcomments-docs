[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Atualmente, você só pode buscar todas as páginas (ou uma única página via `/by-url-id`) associadas à sua conta. Se você deseja uma busca mais refinada, [entre em contato conosco](https://fastcomments.com/auth/my-account/help).

O custo é baseado no número de páginas retornadas, custando `1 crédito por 1000` páginas retornadas, com um mínimo de `1`.

Este endpoint retorna todas as páginas em uma única resposta, sem paginação. Se você precisa das contagens de comentários para muitas páginas, por exemplo para exibi-las em uma lista de artigos, use o
[endpoint de contagem de comentários em massa](/guide-comment-count-widgets.html#comment-count-apis) em vez disso: ele retorna as contagens para até 2.000 valores de `urlId` em uma única chamada e não usa créditos de API.

[inline-code-attrs-start title = 'Exemplo de cURL para Pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição de Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta de Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluído em caso de falha. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Dica Útil

A API `Comment` requer um `urlId`. Você pode chamar a API `Pages` primeiro, para ver como são os valores de `urlId` disponíveis para você.