[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτό το API χρησιμοποιεί σελιδοποίηση, η οποία παρέχεται μέσω της παραμέτρου ερωτήματος `page`. Τα EmailTemplates επιστρέφονται σε σελίδες των `100`, ταξινομημένα κατά `createdAt` και στη συνέχεια κατά `id`.

Το κόστος βασίζεται στον αριθμό των επιστρεφόμενων προτύπων email, με κόστος `1 credit ανά 10` πρότυπα email που επιστρέφονται, με ελάχιστο `1`.

[inline-code-attrs-start title = 'Παράδειγμα cURL για EmailTemplate'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Η σελίδα που θα ανακτηθεί, ξεκινώντας από το 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]