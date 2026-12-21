[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese API verwendet Paginierung, bereitgestellt durch den `skip`-Abfrageparameter. TenantPackages werden in Seiten von `100` zurückgegeben, sortiert nach `createdAt` und `id`.

Die Kosten basieren auf der Anzahl der zurückgegebenen Tenant-Pakete, mit `1 Credit pro 10` zurückgegebenen Tenant-Paketen.

[inline-code-attrs-start title = 'TenantPackage cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Die Anzahl der Tenant-Pakete, die für die Paginierung übersprungen werden sollen. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Bei Fehler enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Bei Fehler enthalten. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]