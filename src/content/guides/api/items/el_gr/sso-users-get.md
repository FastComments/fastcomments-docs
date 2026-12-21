[api-resource-header-start name = 'SSOUser'; route = 'GET /api/v1/sso-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτή η διαδρομή επιστρέφει χρήστες SSO σε σελίδες των `100`. Η σελιδοποίηση παρέχεται μέσω της παραμέτρου `skip`. Οι χρήστες ταξινομούνται κατά `signUpDate` και `id`.

Το κόστος βασίζεται στον αριθμό των χρηστών SSO που επιστρέφονται, με κόστος `1 credit ανά 30` χρήστες SSO που επιστρέφονται, με ελάχιστο το `1`.

[inline-code-attrs-start title = 'Παράδειγμα cURL για SSOUsers'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/sso-users?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απόκρισης SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    reason?: string
    users: SSOUser[]
}
[inline-code-end]