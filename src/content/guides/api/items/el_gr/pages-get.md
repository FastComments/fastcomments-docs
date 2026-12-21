[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Προς το παρόν μπορείτε να ανακτήσετε μόνο όλες τις σελίδες (ή μια μεμονωμένη σελίδα μέσω `/by-url-id`) που σχετίζονται με τον λογαριασμό σας. Αν θέλετε πιο λεπτομερή αναζήτηση, [επικοινωνήστε μαζί μας](https://fastcomments.com/auth/my-account/help).

Το κόστος βασίζεται στον αριθμό των σελίδων που επιστρέφονται, με κόστος `1 credit ανά 1000` σελίδες που επιστρέφονται, με ελάχιστο το `1`.

Αυτό το endpoint επιστρέφει κάθε σελίδα σε μία απάντηση, χωρίς σελιδοποίηση. Αν χρειάζεστε μετρήσεις σχολίων για πολλές σελίδες, για παράδειγμα για να τις εμφανίσετε σε μια λίστα άρθρων, χρησιμοποιήστε το
[bulk comment count endpoint](/guide-comment-count-widgets.html#comment-count-apis) αντ' αυτού: επιστρέφει τις μετρήσεις για έως 2.000 τιμές `urlId` σε μία κλήση και δεν χρησιμοποιεί API credits.

[inline-code-attrs-start title = 'Παράδειγμα cURL για Pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Χρήσιμη Συμβουλή

Το API `Comment` απαιτεί ένα `urlId`. Μπορείτε πρώτα να καλέσετε το API `Pages`, για να δείτε πώς μοιάζουν οι διαθέσιμες τιμές `urlId` που έχετε.