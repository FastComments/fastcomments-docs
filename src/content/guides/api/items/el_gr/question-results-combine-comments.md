[api-resource-header-start name = 'QuestionResultsCombinedWithComments'; route = 'GET /api/v1/question-results-aggregate/combine/comments'; creditsCost = 2; creditsVary = true; api-resource-header-end]

Εδώ πραγματοποιείται ο συνδυασμός αποτελεσμάτων με σχόλια. Χρήσιμο για τη δημιουργία ενός γραφήματος «πρόσφατων θετικών και αρνητικών σχολίων» για ένα προϊόν, για παράδειγμα.

Μπορείτε να αναζητήσετε μέσω ενός εύρους τιμών (συμπεριληπτικά), μία ή περισσότερων ερωτήσεων, και μέσω ημερομηνίας έναρξης (συμπεριληπτικά).

Η δομή της απάντησης έχει ως εξής:

[inline-code-attrs-start title = 'Δομή QuestionResultsCombinedWithCommentsResponse'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
    /** Μια συμβολοσειρά ημερομηνίας που αντιπροσωπεύει πότε υπολογίστηκαν αυτά τα δεδομένα, καθώς ενδέχεται να προέρχονται από την cache. **/
    createdAt: string
    results: CommentAndResult[]
}
[inline-code-end]

Ακολουθούν οι διαθέσιμες παράμετροι ερωτήματος για τη συγκέντρωση:

[inline-code-attrs-start title = 'Δομή αιτήματος QuestionResultsCombineComments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Μπορείτε να συγκεντρώσετε αποτελέσματα για μία ή περισσότερες ερωτήσεις. **/
    questionId: string | string[]
    startDate?: string | number
    urlId?: string
    minValue: number
    maxValue: number
    limit?: number
    forceRecalculate?: boolean
}
[inline-code-end]

Ακολουθεί ένα παράδειγμα αιτήματος:

[inline-code-attrs-start title = 'Παράδειγμα QuestionResultsCombineComments'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation/combine/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id&minValue=5&maxValue=10'
[inline-code-end]

Παράδειγμα απάντησης:

[inline-code-attrs-start title = 'Παράδειγμα απάντησης QuestionResultsCombineComments'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Δομή απάντησης QuestionResultsCombineComments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsCombineCommentsResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    data: QuestionResultsCombinedWithCommentsResponse
}
[inline-code-end]

### Σημειώσεις για την Cache και το Κόστος

- Όταν ορίζεται το `forceRecalculate`, το κόστος είναι πάντα `10`, αντί για το κανονικό `2`.
- Εάν η cache λήξει και τα δεδομένα επανυπολογιστούν, το κόστος παραμένει σταθερό `2` εφόσον δεν ορίζεται το `forceRecalculate`.
- Αυτό γίνεται για να ενθαρρύνεται η χρήση της cache.