[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API é usada para obter comentários para exibição a um usuário. Por exemplo, ela filtra automaticamente
comentários não aprovados ou spam.

O custo é baseado no número de comentários retornados, custando `1 crédito por 30` comentários retornados, com um mínimo de `1`.
Requisições sem `urlId`, `userId` ou `hashTag` pesquisam todo o seu tenant e custam `10x` mais. Por exemplo, buscar 150 comentários
custa `5` créditos com um `urlId`, e `50` créditos apenas com um `fromDate`.

### Paginação

A paginação pode ser feita de duas maneiras, dependendo dos requisitos de desempenho e do caso de uso:

1. Mais rápido: **Paginação Pré-calculada**:
   1. É assim que o FastComments funciona quando você usa nossos widgets e clientes pré-construídos.
   2. Clicar em "próxima" simplesmente incrementa a contagem de páginas.
   3. Você pode pensar nisso como sendo recuperado por um armazenamento chave-valor.
   4. Dessa forma, basta definir um parâmetro `page` começando em `0` e uma direção de ordenação como `direction`.
   5. Os tamanhos de página podem ser personalizados por meio de regras de customização.
2. Mais flexível: **Paginação Flexível**:
   1. Dessa forma, você pode definir parâmetros `limit` e `skip` personalizados. Não passe `page`.
   2. A `direction` de ordenação também é suportada.
   3. `limit` é o número total a retornar após a aplicação de `skip`.
      - Exemplo: defina `skip = 200, limit = 100` quando `page size = 100` e `page = 2`.
   4. Comentários filhos ainda contam na paginação. Você pode contornar isso usando a opção `asTree`.
      - Você pode paginar os filhos via `limitChildren` e `skipChildren`.
      - Você pode limitar a profundidade das threads retornadas via `maxTreeDepth`.

### Threads

1. Ao usar `Paginação Pré-calculada`, os comentários são agrupados por *página* e os comentários em threads afetam a página geral.
   1. Dessa forma, as threads podem ser determinadas no cliente com base em `parentId`.
   2. Por exemplo, com uma página com um comentário de nível superior e 29 respostas, definindo `page=0` na API - você receberá apenas o comentário de nível superior e os 29 filhos.
2. Ao usar `Paginação Flexível`, você pode definir um parâmetro `parentId`.
   1. Defina-o como null para obter apenas comentários de nível superior.
   2. Em seguida, para visualizar as threads, chame a API novamente e passe `parentId`.
   3. Uma solução comum é fazer uma chamada de API para os comentários de nível superior e, em seguida, fazer chamadas de API em paralelo para obter os comentários dos filhos de cada comentário.
3. __NOVO A partir de fevereiro de 2023!__ Buscar como uma árvore usando `&asTree=true`.
   1. Você pode pensar nisso como `Paginação Flexível como uma Árvore`.
   2. Apenas os comentários de nível superior contam na paginação.
   3. Defina `parentId=null` para iniciar a árvore na raiz (você deve definir `parentId`).
   4. Defina `skip` e `limit` para a paginação.
   5. Defina `asTree` como `true`.
   6. O custo em créditos aumenta em `2x`, pois nosso backend precisa fazer muito mais trabalho nesse cenário.
   7. Defina `maxTreeDepth`, `limitChildren` e `skipChildren` conforme desejado.

### Árvores Explicadas

Ao usar `asTree`, pode ser difícil raciocinar sobre a paginação. Aqui está um gráfico útil:

<div class="screenshot white-bg">
    <div class="title">Diagrama de Paginação em Árvore</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Diagrama de Paginação em Árvore" />
</div>

### Buscando Comentários no Contexto de um Usuário

A API `/comments` pode ser usada em dois contextos, para diferentes casos de uso:

- Para retornar comentários ordenados e marcados com informações para construir seu próprio cliente.
  - Nesse caso, defina um parâmetro de consulta `contextUserId`.
- Para buscar comentários do seu backend para integrações personalizadas.
  - A plataforma usará este modo por padrão sem `contextUserId`.

[inline-code-attrs-start title = 'Paginação Pré-calculada de Comentários'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Paginação Flexível de Comentários'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Paginação Flexível de Comentários no Contexto de Usuário'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Paginação Flexível de Comentários no Contexto de Usuário Apenas para Comentários de Nível Superior'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Obter Comentários como uma Árvore

É possível obter os comentários retornados como uma árvore, com a paginação contando apenas os comentários de nível superior.

[inline-code-attrs-start title = 'Comentários Como Árvore no Contexto de Usuário'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Quer obter apenas os comentários de nível superior e os filhos imediatos? Aqui está uma maneira:

[inline-code-attrs-start title = 'Comentários Como Árvore com Profundidade Máxima'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

No entanto, na sua UI você pode precisar saber se deve mostrar um botão "mostrar respostas" em
cada comentário. Ao buscar comentários como uma árvore, há uma propriedade `hasChildren` adicionada
aos comentários quando aplicável.

### Obter Comentários como uma Árvore, Pesquisando por Hash Tag

É possível pesquisar por hashtag usando a API, em todo o seu tenant (não limitado a uma página, ou `urlId`).

Neste exemplo, omitimos `urlId` e pesquisamos por múltiplas hashtags. A API retornará apenas comentários que tenham todas as hashtags solicitadas.

[inline-code-attrs-start title = 'Comentários Como Árvore no Contexto de Usuário, Por Hash Tag'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Todos os Parâmetros de Requisição

[inline-code-attrs-start title = 'Estrutura de Requisição de Comentários'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** The urlId (page url, or article id) the comments are associated with. **/
    urlId?: string
    /** Limit the comments returned by this user. **/
    userId?: string
    /** Use this to search by hashtag. To drill down to the intersection of multiple hashtags, do &hashTag=a&hashTag=b. **/
    hashTag?: string
    /** Only return comments with a date at or after this time, in milliseconds since epoch. Without urlId, userId, or hashTag the credit cost is 10x. **/
    fromDate?: number
    /** Only return comments with a date at or before this time, in milliseconds since epoch. Without urlId, userId, or hashTag the credit cost is 10x. **/
    toDate?: number
    /** The sort direction. Default is MR (Most Relevant). Other options are OF (Oldest First) and NF (Newest First). **/
    direction?: 'MR' | 'OF' | 'NF'
    /** Precalculated Pagination: The page to fetch, starting with 0. Pass -1 for all comments (up to 250). **/
    page?: number
    /** Flexible Pagination: How many comments should we return? **/
    limit?: number
    /** Flexible Pagination: How many child comments should we return for each parent? **/
    limitChildren?: number
    /** Flexible Pagination: How many comments should we skip? **/
    skip?: number
    /** Flexible Pagination: How many child comments should we skip for each parent? **/
    skipChildren?: number
    /** For determining blocked and flagged comments. **/
    contextUserId?: string
    /** For determining blocked and flagged comments. **/
    anonUserId?: string
    /** For fetching child comments. **/
    parentId?: string
    /** For fetching as a tree. **/
    asTree?: boolean
    /** How far into the tree should we return data? 0 returns no children. 1 returns immediate children, etc. **/
    maxTreeDepth?: number
}
[inline-code-end]

### A Resposta

[inline-code-attrs-start title = 'Estrutura de Resposta de Comentários'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'missing-date' | 'unauthorized-page' | 'invalid-pagination-request' | 'invalid-limit' | 'invalid-limit-children' | 'invalid-skip' | 'invalid-skip-children' | 'invalid-max-tree-depth'
    /** Included on failure. **/
    reason?: string
    /** The comments! **/
    comments: Comment[]
}
[inline-code-end]

### Dicas Úteis

#### URL ID

Você provavelmente vai querer usar a API `Comment` com o parâmetro `urlId`. Você pode chamar a API `Pages` primeiro, para ver como são os valores de `urlId` disponíveis para você.

#### Ações Anônimas

Para comentários anônimos, você provavelmente vai querer passar `anonUserId` ao buscar comentários e ao realizar marcações e bloqueios.

(!) Isso é exigido por muitas lojas de aplicativos, pois os usuários devem poder marcar conteúdo criado por usuários que podem ver, mesmo que não estejam logados. Não fazer isso pode fazer com que seu aplicativo seja removido da referida loja.

#### Comentários Não Sendo Retornados

Verifique se seus comentários estão aprovados e não são spam.