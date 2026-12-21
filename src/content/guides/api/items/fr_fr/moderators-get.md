[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette API utilise la pagination, fournie par le paramètre de requête `skip`. Les modérateurs sont renvoyés par pages de `100`, triés par `createdAt` et `id`.

Le coût est basé sur le nombre de modérateurs renvoyés, à raison de `1 crédit par 10` modérateurs renvoyés.

[inline-code-attrs-start title = 'Exemple cURL de modérateur'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête de modérateur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Le nombre de modérateurs à ignorer pour la pagination. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse de modérateur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d\'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d\'échec. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]