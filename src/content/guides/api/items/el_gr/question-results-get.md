[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτή η διαδρομή επιστρέφει έως 1000 αντικείμενα `QuestionResults` κάθε φορά, με σελιδοποίηση. Το κόστος είναι 1 ανά κάθε 100 αντικείμενα. Ταξινομούνται κατά `createdAt`, αύξουσα σειρά. Μπορείτε να φιλτράρετε με διάφορες παραμέτρους.

[inline-code-attrs-start title = 'Παράδειγμα QuestionResults'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Για σελιδοποίηση. Ξεκινά από το 0. **/
    skip?: number
    /** Για σελιδοποίηση. **/
    limit?: number
    /** Λήψη των αποτελεσμάτων από συγκεκριμένη σελίδα. **/
    urlId?: string
    /** Λήψη των αποτελεσμάτων από συγκεκριμένο χρήστη. **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]