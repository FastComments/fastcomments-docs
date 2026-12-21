[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Liste les votes individuels qui composent les comptages d'un sondage, du plus ancien au plus récent. Un crédit par tranche de 100 votes renvoyés.

Un sondage appartient à un commentaire, les votes sont donc lus un sondage à la fois et `commentId` est requis. Affinez davantage
avec `voterId` pour vérifier comment une personne a voté, ou avec `optionId` pour lister tous ceux qui ont choisi une option donnée.

Au maximum 1000 votes sont renvoyés par appel. Utilisez `skip` pour paginer davantage.

Le paramètre `privacy` du sondage est respecté : les votes d'un sondage anonyme ne peuvent pas être lus, et la requête échoue
avec `poll-anonymous`. Consultez la structure `PollVote` pour plus de détails.

[inline-code-attrs-start title = 'Exemple cURL de PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Structure de la réponse PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Inclus en cas d'échec. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Compter les votes par option

Vous n'avez pas besoin d'additionner ces votes pour obtenir les résultats - le sondage contient ses propres comptages. Lisez le sondage avec
`GET /api/v1/polls/:commentId` à la place, et utilisez cette API lorsque vous avez besoin de savoir qui a voté.

### Tous les sondages d'une page

Il n'existe pas de liste des votes à l'échelle d'une page. Pour faire un rapport sur une page entière, récupérez ses commentaires avec
`GET /api/v1/comments`, qui renvoie le sondage de chaque commentaire et ses comptages, puis lisez les votes des
sondages qui vous intéressent.