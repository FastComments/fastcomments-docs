[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Μεμονωμένες σελίδες μπορούν να ανακτηθούν μέσω του αντίστοιχου `urlId` τους. Αυτό μπορεί να είναι χρήσιμο για την αναζήτηση τίτλων σελίδων ή αριθμών σχολίων.

Για να λάβετε αριθμούς σχολίων για πολλές σελίδες ταυτόχρονα, χρησιμοποιήστε το [bulk comment count endpoint](/guide-comment-count-widgets.html#comment-count-apis), το οποίο δέχεται έως 2.000 τιμές `urlId` σε μία κλήση.

[inline-code-attrs-start title = 'Παράδειγμα cURL για σελίδα ανά URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή αιτήματος σελίδας ανά URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή απόκρισης σελίδας ανά URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Χρήσιμη συμβουλή

Θυμηθείτε να κωδικοποιείτε τιμές σε URI, όπως το `urlId`.