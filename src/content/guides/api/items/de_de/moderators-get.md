[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese API verwendet Paginierung, die über den `skip`-Abfrageparameter bereitgestellt wird. Moderatoren werden in Seiten von `100` zurückgegeben, sortiert nach `createdAt` und `id`.

Die Kosten basieren auf der Anzahl der zurückgegebenen Moderatoren, mit `1 Credit pro 10` zurückgegebenen Moderatoren.

[inline-code-attrs-start title = 'Moderator cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Moderator-Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Die Anzahl der Moderatoren, die für die Paginierung übersprungen werden sollen. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Moderator-Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** Bei Fehler enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Bei Fehler enthalten. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]