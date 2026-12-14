[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Páginas individuais podem ser obtidas pelo seu `urlId` correspondente. Isso pode ser útil para consultar títulos de páginas ou contagens de comentários.

Para obter contagens de comentários de várias páginas de uma vez, use o [endpoint de contagem de comentários em massa](/guide-comment-count-widgets.html#comment-count-apis), que aceita até 2.000 valores de `urlId` em uma única chamada.

[inline-code-attrs-start title = 'Exemplo de cURL de Página por URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição de Página por URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta de Página por URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Incluído em caso de falha. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Dica Útil

Lembre-se de fazer o URI Encode de valores como o `urlId`.