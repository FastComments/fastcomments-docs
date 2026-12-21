[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette API renvoie les tenants gérés par votre tenant.

La pagination est fournie par le paramètre de requête `skip`. Les tenants sont renvoyés par pages de `100`, triés par `signUpDate` et `id`.

Le coût est basé sur le nombre de tenants renvoyés, soit `1 crédit par 10` tenants renvoyés.

[inline-code-attrs-start title = 'Exemple cURL de Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Vous pouvez définir des paramètres `meta` sur les objets `Tenant` et rechercher les tenants correspondants. Par exemple, pour la clé `someKey` et la valeur meta `some-value`, nous pouvons
construire un objet JSON avec cette paire clé/valeur puis l'encoder en URI comme paramètre de requête pour filtrer :

[inline-code-attrs-start title = 'Exemple cURL de requête de Tenant par Meta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Le nombre de tenants à ignorer pour la pagination. **/
    skip?: number
    /** Filtrer par paramètres meta. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d'échec. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]