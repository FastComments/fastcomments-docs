[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Lista os votos individuais por trás das contagens de uma enquete, do mais antigo para o mais recente. Um crédito por 100 votos retornados.

Uma enquete pertence a um comentário, então os votos são lidos uma enquete por vez e `commentId` é obrigatório. Restrinja ainda mais
com `voterId` para verificar como uma pessoa votou, ou com `optionId` para listar todos que escolheram uma determinada opção.

No máximo 1000 votos são retornados por chamada. Use `skip` para paginar por mais.

A configuração de `privacy` da enquete é respeitada: os votos de uma enquete anônima não podem ser lidos, e a requisição falha
com `poll-anonymous`. Veja a estrutura `PollVote` para detalhes.

[inline-code-attrs-start title = 'Exemplo de cURL para PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Contando Votos Por Opção

Você não precisa somar esses valores para obter os resultados - a enquete carrega suas próprias contagens. Leia a enquete com
`GET /api/v1/polls/:commentId` em vez disso, e use esta API quando precisar saber quem votou.

### Cada Enquete Em Uma Página

Não existe uma listagem de votos de toda a página. Para gerar relatórios sobre uma página inteira, busque os comentários dela com
`GET /api/v1/comments`, que retorna a enquete de cada comentário e suas contagens, e então leia os votos das
enquetes que lhe interessam.