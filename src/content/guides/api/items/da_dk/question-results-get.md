[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dette endpoint returnerer op til 1000 `QuestionResults` objekter ad gangen, pagineret. Omkostningerne er 1 pr. 100 objekter. De er
sorteret efter `createdAt`, stigende. Du kan filtrere efter forskellige parametre.

[inline-code-attrs-start title = 'QuestionResults Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Til paginering. Starter ved 0. **/
    skip?: number
    /** Til paginering. **/
    limit?: number
    /** Hent resultaterne fra en bestemt side. **/
    urlId?: string
    /** Hent resultaterne fra en bestemt bruger. **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** Inkluderet ved fejl. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inkluderet ved fejl. **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]