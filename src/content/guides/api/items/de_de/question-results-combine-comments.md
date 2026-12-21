[api-resource-header-start name = 'QuestionResultsCombinedWithComments'; route = 'GET /api/v1/question-results-aggregate/combine/comments'; creditsCost = 2; creditsVary = true; api-resource-header-end]

Hier erfolgt die Kombination der Ergebnisse mit Kommentaren. Nützlich, um beispielsweise ein Diagramm der „letzten positiven und negativen Kommentare" für ein Produkt zu erstellen.

Sie können über einen Wertebereich (inklusiv), eine oder mehrere Fragen und über ein Startdatum (inklusiv) suchen.

Die Antwortstruktur sieht wie folgt aus:

[inline-code-attrs-start title = 'QuestionResultsCombinedWithCommentsResponse Struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
    /** Ein Datumsstring, der angibt, wann diese Daten berechnet wurden, da sie aus dem Cache stammen könnten. **/
    createdAt: string
    results: CommentAndResult[]
}
[inline-code-end]

Hier sind die für die Aggregation verfügbaren Abfrageparameter:

[inline-code-attrs-start title = 'QuestionResultsCombineComments Request-Struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Sie können Ergebnisse für eine oder mehrere Fragen aggregieren. **/
    questionId: string | string[]
    startDate?: string | number
    urlId?: string
    minValue: number
    maxValue: number
    limit?: number
    forceRecalculate?: boolean
}
[inline-code-end]

Hier ist ein Beispiel-Request:

[inline-code-attrs-start title = 'QuestionResultsCombineComments Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation/combine/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id&minValue=5&maxValue=10'
[inline-code-end]

Beispielantwort:

[inline-code-attrs-start title = 'QuestionResultsCombineComments Antwortbeispiel'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'QuestionResultsCombineComments Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsCombineCommentsResponse {
    status: 'success' | 'failed'
    /** Wird bei Fehlschlag mitgeliefert. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Wird bei Fehlschlag mitgeliefert. **/
    reason?: string
    data: QuestionResultsCombinedWithCommentsResponse
}
[inline-code-end]

### Hinweise zu Caching und Kosten

- Wenn `forceRecalculate` angegeben ist, betragen die Kosten immer `10` statt der normalen `2`.
- Wenn der Cache abläuft und die Daten neu berechnet werden, betragen die Kosten weiterhin konstant `2`, sofern `forceRecalculate` nicht angegeben ist.
- Dies soll die Nutzung des Caches fördern.