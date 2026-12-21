[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Permet de récupérer les votes laissés par un utilisateur sur un `urlId` donné. Prend un `userId` qui peut être n'importe quel utilisateur FastComments.com ou `SSO User`.

Le coût est basé sur le nombre de votes renvoyés, soit `1 crédit pour 1000` votes renvoyés, avec un minimum de `1`.

C'est utile si vous souhaitez afficher si un utilisateur a voté sur un commentaire. Lors de la récupération des commentaires, appelez simplement cette API en même temps pour l'utilisateur avec le
même `urlId`.

Si vous utilisez le vote anonyme, vous devrez plutôt passer `anonUserId`.

[inline-code-attrs-start title = 'Exemple cURL de Votes For User'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Exemple cURL de Votes For Anon User'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Notez que les votes anonymes apparaîtront dans la liste `appliedAuthorizedVotes`. Ils sont considérés comme autorisés car ils ont été créés via l'API avec une clé API.

[inline-code-attrs-start title = 'Structure de la requête Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Inclus en cas d'échec. **/
    reason?: string
    /** Votes autorisés et vérifiés, appliqués à leurs commentaires correspondants. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes en attente de vérification, pas encore appliqués à leurs commentaires correspondants. **/
    pendingVotes: Vote[]
}
[inline-code-end]