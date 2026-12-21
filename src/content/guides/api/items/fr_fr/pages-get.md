[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Vous ne pouvez actuellement récupérer que toutes les pages (ou une seule page via `/by-url-id`) associées à votre compte. Si vous souhaitez une recherche plus fine, [contactez-nous](https://fastcomments.com/auth/my-account/help).

Le coût est basé sur le nombre de pages renvoyées, soit `1 crédit pour 1000` pages renvoyées, avec un minimum de `1`.

Cet endpoint renvoie toutes les pages en une seule réponse, sans pagination. Si vous avez besoin du nombre de commentaires pour de nombreuses pages, par exemple pour les afficher dans une liste d'articles, utilisez plutôt
[l'endpoint de comptage de commentaires en masse](/guide-comment-count-widgets.html#comment-count-apis) : il renvoie les comptes pour jusqu'à 2 000 valeurs de `urlId` en un seul appel et n'utilise aucun crédit API.

[inline-code-attrs-start title = 'Exemple cURL des pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d'échec. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Astuce utile

L'API `Comment` nécessite un `urlId`. Vous pouvez d'abord appeler l'API `Pages`, pour voir à quoi ressemblent les valeurs de `urlId` disponibles.