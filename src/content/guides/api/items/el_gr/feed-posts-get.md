[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; api-resource-header-end]

Ανακτά τις αναρτήσεις σε ένα feed, με τις νεότερες πρώτες. Η σελιδοποίηση βασίζεται σε cursor: περάστε το `id` της τελευταίας ανάρτησης που λάβατε ως
`afterId` για να λάβετε την επόμενη σελίδα.

Κοστίζει μία μονάδα credits ανά δέκα αναρτήσεις που επιστρέφονται, με ελάχιστο μία μονάδα credit.

[inline-code-attrs-start title = 'Παράδειγμα cURL για FeedPost'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Επιστρέφει αναρτήσεις μετά από αυτό το αναγνωριστικό ανάρτησης. Παραλείψτε το για την πρώτη σελίδα. Αποτυγχάνει με pagination-id-not-found όταν δεν υπάρχει τέτοια ανάρτηση. **/
    afterId?: string
    /** Προεπιλογή 10. Μέγιστο 1000. **/
    limit?: number
    /** Επιστρέφει μόνο αναρτήσεις με αυτές τις ετικέτες. Επαναλάβετε την παράμετρο για περισσότερες από μία ετικέτες. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    /** Κάθε ανάρτηση έχει id αντί για _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]