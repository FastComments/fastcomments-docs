[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Os votos devem ser buscados por `urlId`.

O custo é baseado no número de votos retornados, custando `1 crédito por 1000` votos retornados, com um mínimo de `1`.

### Tipos de Votos

Existem três tipos de votos:

- Votos Autenticados, que são aplicados ao comentário correspondente. Você pode criá-los através desta API.
- Votos Autenticados, que estão **pendentes** de verificação e, portanto, ainda não foram aplicados ao comentário. Estes são criados quando um usuário usa o mecanismo de *login to vote* do FastComments.com.
- Votos Anônimos, que são aplicados ao comentário correspondente. Estes são criados junto com comentários anônimos.

Eles são retornados em listas separadas na API para reduzir a confusão.

[inline-code-attrs-start title = 'Exemplo de cURL para Votos'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição de Votos'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta de Votos'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Incluído em caso de falha. **/
    reason?: string
    /** Votos autorizados e verificados, aplicados aos seus comentários correspondentes. **/
    appliedAuthorizedVotes: Vote[]
    /** Votos anônimos, aplicados aos seus comentários correspondentes. **/
    appliedAnonymousVotes: Vote[]
    /** Votos pendentes de verificação, ainda não aplicados aos seus comentários correspondentes. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Observações sobre Votos Anônimos

Observe que os votos anônimos criados através desta API aparecerão na lista `appliedAuthorizedVotes`. Eles são considerados autorizados, pois foram criados via API com uma chave de API.

A estrutura `appliedAnonymousVotes` é para votos criados sem um e-mail, chave de API, etc.