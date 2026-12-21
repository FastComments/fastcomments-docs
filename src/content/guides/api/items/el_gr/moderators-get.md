[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτό το API χρησιμοποιεί σελιδοποίηση, που παρέχεται μέσω της παραμέτρου query `skip`. Οι moderators επιστρέφονται σε σελίδες των `100`, ταξινομημένοι κατά `createdAt` και `id`.

Το κόστος βασίζεται στον αριθμό των moderators που επιστρέφονται, με κόστος `1 credit ανά 10` moderators που επιστρέφονται.

[inline-code-attrs-start title = 'Παράδειγμα cURL για Moderators'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος Moderators'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Ο αριθμός των moderators που θα παραλειφθούν για σελιδοποίηση. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης Moderators'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]