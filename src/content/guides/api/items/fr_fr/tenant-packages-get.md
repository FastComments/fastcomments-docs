[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette API utilise la pagination, fournie par le paramètre de requête `skip`. Les TenantPackages sont renvoyés par pages de `100`, triés par `createdAt` et `id`.

Le coût est basé sur le nombre de packages de tenant renvoyés, à raison de `1 crédit par 10` packages de tenant renvoyés.

[inline-code-attrs-start title = 'Exemple cURL TenantPackage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Le nombre de packages de tenant à ignorer pour la pagination. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d\'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d\'échec. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]