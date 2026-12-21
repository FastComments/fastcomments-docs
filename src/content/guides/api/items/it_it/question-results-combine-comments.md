[api-resource-header-start name = 'QuestionResultsCombinedWithComments'; route = 'GET /api/v1/question-results-aggregate/combine/comments'; creditsCost = 2; creditsVary = true; api-resource-header-end]

Qui avviene la combinazione dei risultati con i commenti. Utile, ad esempio, per creare un grafico dei "commenti positivi e negativi recenti" per un prodotto.

È possibile effettuare ricerche tramite un intervallo di valori (inclusivo), una o più domande, e tramite una data di inizio (inclusiva).

La struttura della risposta è la seguente:

[inline-code-attrs-start title = 'Struttura di QuestionResultsCombinedWithCommentsResponse'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SimpleComment {
    id: string
    commenterName: string
    userId?: string
    date: string
    commentHTML: string
}

interface SimpleQuestionResult {
    id: string
    value: number
}

interface CommentAndResult {
    comment: SimpleComment
    result: SimpleQuestionResult
}

interface QuestionResultsCombinedWithCommentsResponse {
    /** Una stringa data che rappresenta quando questi dati sono stati calcolati, dato che potrebbero provenire dalla cache. **/
    createdAt: string
    results: CommentAndResult[]
}
[inline-code-end]

Ecco i parametri di query disponibili per l'aggregazione:

[inline-code-attrs-start title = 'Struttura della richiesta QuestionResultsCombineComments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Puoi aggregare i risultati per una o più domande. **/
    questionId: string | string[]
    startDate?: string | number
    urlId?: string
    minValue: number
    maxValue: number
    limit?: number
    forceRecalculate?: boolean
}
[inline-code-end]

Ecco un esempio di richiesta:

[inline-code-attrs-start title = 'Esempio di QuestionResultsCombineComments'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation/combine/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id&minValue=5&maxValue=10'
[inline-code-end]

Esempio di risposta:

[inline-code-attrs-start title = 'Esempio di risposta QuestionResultsCombineComments'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "createdAt": "2023-08-30T00:00:00.000Z",
    "results": [
        {
            "comment": {
                "id": "some-id",
                "commentHTML": "test-2",
                "commenterName": "Test",
                "date": "2023-08-30T00:00:00.000Z",
                "userId": "some-user-id"
            },
            "result": {
                "id": "some-id",
                "value": 10
            }
        },
        {
            "comment": {
                "id": "some-id",
                "commentHTML": "test-0",
                "commenterName": "Some Name",
                "date": "2023-08-30T00:00:00.000Z",
                "userId": "some-user-id"
            },
            "result": {
                "id": "some-id",
                "value": 5
            }
        }
    ]
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della risposta QuestionResultsCombineComments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsCombineCommentsResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di errore. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluso in caso di errore. **/
    reason?: string
    data: QuestionResultsCombinedWithCommentsResponse
}
[inline-code-end]

### Note su Caching e Costi

- Quando viene specificato `forceRecalculate` il costo è sempre `10`, invece del normale `2`.
- Se la cache scade e i dati vengono ricalcolati, il costo rimane comunque costante a `2` se `forceRecalculate` non viene specificato.
- Questo per incentivare l'uso della cache.