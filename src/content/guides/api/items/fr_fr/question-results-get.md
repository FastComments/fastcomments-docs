[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette route renvoie jusqu'à 1000 objets `QuestionResults` à la fois, de manière paginée. Le coût est de 1 pour chaque tranche de 100 objets. Ils sont
triés par `createdAt`, par ordre croissant. Vous pouvez filtrer selon divers paramètres.

[inline-code-attrs-start title = 'Exemple de QuestionResults'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Pour la pagination. Commence à 0. **/
    skip?: number
    /** Pour la pagination. **/
    limit?: number
    /** Obtenir les résultats d'une page spécifique. **/
    urlId?: string
    /** Obtenir les résultats d'un utilisateur spécifique. **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d'échec. **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]