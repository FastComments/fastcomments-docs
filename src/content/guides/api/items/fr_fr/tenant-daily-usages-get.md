[api-resource-header-start name = 'TenantDailyUsage'; route = 'GET /api/v1/tenant-daily-usage'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette route permet de rechercher l'utilisation d'un tenant par année, mois et jour. Jusqu'à 365 objets peuvent être renvoyés, et le coût est de 1 crédit API par tranche de 10 objets.

Les objets de réponse sont triés par date de création (les plus anciens en premier).

[inline-code-attrs-start title = 'Exemple cURL de recherche TenantDailyUsage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-daily-usage?tenantId=demo&API_KEY=DEMO_API_SECRET&yearNumber=2022&monthNumber=2&dayNumber=10'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageQueryParams {
    tenantId: string
    API_KEY: string
    /** Basé sur UTC. **/
    yearNumber?: number
    /** Base zéro. Basé sur UTC. **/
    monthNumber?: number
    /** Base un. Basé sur UTC. **/
    dayNumber?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found'
    /** Inclus en cas d'échec. **/
    reason?: string
    tenantDailyUsages: TenantDailyUsage[]
}
[inline-code-end]