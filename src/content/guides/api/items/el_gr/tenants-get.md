[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτό το API επιστρέφει tenants που διαχειρίζεται ο tenant σας.

Η σελιδοποίηση παρέχεται μέσω της παραμέτρου query `skip`. Οι tenants επιστρέφονται σε σελίδες των `100`, ταξινομημένοι κατά `signUpDate` και `id`.

Το κόστος βασίζεται στον αριθμό των tenants που επιστρέφονται, με κόστος `1 credit ανά 10` tenants που επιστρέφονται.

[inline-code-attrs-start title = 'Παράδειγμα cURL για Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Μπορείτε να ορίσετε παραμέτρους `meta` στα αντικείμενα `Tenant` και να κάνετε αναζήτηση για tenants που ταιριάζουν. Για παράδειγμα, για το κλειδί `someKey` και την τιμή meta `some-value`, μπορούμε
να κατασκευάσουμε ένα JSON αντικείμενο με αυτό το ζεύγος κλειδί/τιμή και στη συνέχεια να το κωδικοποιήσουμε ως URI ως παράμετρο query για φιλτράρισμα:

[inline-code-attrs-start title = 'Παράδειγμα cURL αναζήτησης Tenant κατά Meta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή αιτήματος Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Ο αριθμός των tenants που θα παραλειφθούν για σελιδοποίηση. **/
    skip?: number
    /** Φιλτράρισμα κατά παραμέτρους meta. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή απάντησης Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]