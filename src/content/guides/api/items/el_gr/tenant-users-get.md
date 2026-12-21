[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτό το API χρησιμοποιεί σελιδοποίηση, η οποία παρέχεται μέσω της παραμέτρου query `skip`. Τα TenantUsers επιστρέφονται σε σελίδες των `100`, ταξινομημένα κατά `signUpDate`, `username` και `id`.

Το κόστος βασίζεται στον αριθμό των χρηστών tenant που επιστρέφονται, με κόστος `1 credit ανά 10` χρήστες tenant που επιστρέφονται.

[inline-code-attrs-start title = 'Παράδειγμα cURL για TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Ο αριθμός των χρηστών tenant που θα παραλειφθούν για σελιδοποίηση. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απόκρισης TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]