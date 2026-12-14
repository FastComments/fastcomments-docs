[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Les pages individuelles peuvent être récupérées via leur `urlId` correspondant. Cela peut être utile pour rechercher des titres de pages ou des nombres de commentaires.

Pour obtenir les nombres de commentaires de plusieurs pages à la fois, utilisez l'[endpoint de comptage de commentaires en masse](/guide-comment-count-widgets.html#comment-count-apis), qui accepte jusqu'à 2 000 valeurs `urlId` en un seul appel.

[inline-code-attrs-start title = 'Exemple cURL de Page par URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête Page par URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse Page par URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Inclut en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Inclut en cas d'échec. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Astuce utile

Pensez à encoder en URI les valeurs comme le `urlId`.