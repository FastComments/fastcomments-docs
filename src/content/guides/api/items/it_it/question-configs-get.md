[api-resource-header-start name = 'QuestionConfig'; route = 'GET /api/v1/question-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questa rotta restituisce fino a 1000 oggetti `QuestionConfig` alla volta, con paginazione. Il costo è 1 ogni 100 oggetti. Sono
ordinati per testo della domanda in ordine crescente (campo `question`).

[inline-code-attrs-start title = 'Esempio di QuestionConfig'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Richiesta QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigRequestByIdQueryParams {
    tenantId: string
    API_KEY: string
    /** Per la paginazione. Inizia da 0. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Risposta QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigByIdResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di errore. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluso in caso di errore. **/
    reason?: string
    questionConfigs: QuestionConfig[]
}
[inline-code-end]