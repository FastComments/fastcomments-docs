[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese API verwendet Paginierung, bereitgestellt durch den `skip`-Abfrageparameter. TenantUsers werden in Seiten von `100` zurückgegeben, sortiert nach `signUpDate`, `username` und `id`.

Die Kosten basieren auf der Anzahl der zurückgegebenen Tenant-Benutzer, mit `1 Credit pro 10` zurückgegebenen Tenant-Benutzern.

[inline-code-attrs-start title = 'TenantUser cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Die Anzahl der Tenant-Benutzer, die für die Paginierung übersprungen werden sollen. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Im Fehlerfall enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Im Fehlerfall enthalten. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]