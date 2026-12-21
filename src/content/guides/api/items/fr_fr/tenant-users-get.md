[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette API utilise la pagination, fournie par le paramètre de requête `skip`. Les TenantUsers sont renvoyés par pages de `100`, triés par `signUpDate`, `username` et `id`.

Le coût est basé sur le nombre d'utilisateurs de tenant renvoyés, soit `1 crédit par 10` utilisateurs de tenant renvoyés.

[inline-code-attrs-start title = 'Exemple cURL TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Le nombre d'utilisateurs de tenant à ignorer pour la pagination. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d'échec. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]