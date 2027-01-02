[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Αυτή η διαδρομή παρέχει τη δυνατότητα προσθήκης ενός μεμονωμένου `Tenant`.

Η δημιουργία ενός `Tenant` έχει τους εξής περιορισμούς:

- Απαιτείται ένα `name`.
- Απαιτείται ένα `domainConfiguration`.
- Οι παρακάτω τιμές δεν επιτρέπεται να δοθούν κατά τη δημιουργία ενός `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- Το `signUpDate` δεν επιτρέπεται να βρίσκεται στο μέλλον.
- Το `name` δεν επιτρέπεται να υπερβαίνει τους `200 χαρακτήρες`.
- Το `email` δεν επιτρέπεται να υπερβαίνει τους `300 χαρακτήρες`.
- Το `email` πρέπει να είναι μοναδικό σε όλους τους tenants του FastComments.com.
- Δεν επιτρέπεται να δημιουργήσετε tenants αν ο γονικός tenant δεν έχει ορισμένο έγκυρο `TenantPackage`.
  - Αν ο tenant σας δημιουργήθηκε μέσω του FastComments.com, αυτό δεν θα πρέπει να αποτελεί πρόβλημα.
- Δεν επιτρέπεται να δημιουργήσετε περισσότερους tenants από όσους ορίζονται στο `maxWhiteLabeledTenants` του πακέτου σας.
- Πρέπει να ορίσετε την παράμετρο query `tenantId`, η οποία είναι το id του `γονικού tenant` σας με ενεργοποιημένο το white labeling.
- Τα `allowedExtensionScripts` και `allowedExtensionDomains` δεν επιτρέπεται να έχουν περισσότερες από `100` εγγραφές το καθένα.
- Κάθε `uri` στο `allowedExtensionScripts` πρέπει να είναι η πλήρης `https` διεύθυνση URL ενός script.
- Κάθε `uri` στο `allowedExtensionDomains` πρέπει να είναι ένα domain. Wildcards και δημόσια CDNs δεν γίνονται δεκτά. Δείτε το <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

Μπορούμε να δημιουργήσουμε ένα `Tenant` με λίγες μόνο παραμέτρους:

[inline-code-attrs-start title = 'Παράδειγμα cURL δημιουργίας Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Some Name",
	"email": "someone@someone.com",
    "domainConfiguration": [ { "domain": "somedomain.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή αιτήματος δημιουργίας Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή απόκρισης δημιουργίας Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Included on failure. **/
    reason?: string
    tenant?: Tenant; // We return the complete created tenant on success.
}
[inline-code-end]