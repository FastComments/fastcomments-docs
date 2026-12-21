[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese API verwendet Paginierung, bereitgestellt durch den `page`-Abfrageparameter. EmailTemplates werden in Seiten von `100` zurückgegeben, sortiert nach `createdAt` und dann `id`.

Die Kosten basieren auf der Anzahl der zurückgegebenen E-Mail-Vorlagen, mit `1 Credit pro 10` zurückgegebenen E-Mail-Vorlagen, mindestens `1`.

[inline-code-attrs-start title = 'EmailTemplate cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Die abzurufende Seite, beginnend mit 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Im Fehlerfall enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Im Fehlerfall enthalten. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]