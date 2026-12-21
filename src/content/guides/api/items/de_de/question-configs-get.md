[api-resource-header-start name = 'QuestionConfig'; route = 'GET /api/v1/question-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dieser Endpunkt liefert bis zu 1000 `QuestionConfig`-Objekte gleichzeitig, paginiert. Die Kosten betragen 1 pro 100 Objekte. Sie sind
nach Fragetext aufsteigend sortiert (`question`-Feld).

[inline-code-attrs-start title = 'QuestionConfig Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'QuestionConfig Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigRequestByIdQueryParams {
    tenantId: string
    API_KEY: string
    /** Für Paginierung. Beginnt bei 0. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'QuestionConfig Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigByIdResponse {
    status: 'success' | 'failed'
    /** Bei Fehlschlag enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Bei Fehlschlag enthalten. **/
    reason?: string
    questionConfigs: QuestionConfig[]
}
[inline-code-end]