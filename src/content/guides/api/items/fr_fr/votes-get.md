[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Les votes doivent être récupérés par `urlId`.

Le coût est basé sur le nombre de votes retournés, soit `1 crédit par 1000` votes retournés, avec un minimum de `1`.

### Types de votes

Il existe trois types de votes :

- Les votes authentifiés, qui sont appliqués au commentaire correspondant. Vous pouvez les créer via cette API.
- Les votes authentifiés, qui sont **en attente** de vérification, et donc pas encore appliqués au commentaire. Ceux-ci sont créés lorsqu'un utilisateur utilise le mécanisme *login to vote* de FastComments.com.
- Les votes anonymes, qui sont appliqués au commentaire correspondant. Ceux-ci sont créés en même temps que les commentaires anonymes.

Ils sont retournés dans des listes séparées par l'API pour éviter toute confusion.

[inline-code-attrs-start title = 'Exemple cURL de votes'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête de votes'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse de votes'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Inclus en cas d'échec. **/
    reason?: string
    /** Votes autorisés et vérifiés, appliqués à leurs commentaires correspondants. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes anonymes, appliqués à leurs commentaires correspondants. **/
    appliedAnonymousVotes: Vote[]
    /** Votes en attente de vérification, pas encore appliqués à leurs commentaires correspondants. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Notes sur les votes anonymes

Notez que les votes anonymes créés via cette API apparaîtront dans la liste `appliedAuthorizedVotes`. Ils sont considérés comme autorisés puisqu'ils ont été créés via l'API avec une clé API.

La structure `appliedAnonymousVotes` concerne les votes créés sans email, clé API, etc.