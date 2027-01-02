[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Αυτό το API endpoint παρέχει τη δυνατότητα ενημέρωσης ενός `Tenant` μέσω `id`.

Η ενημέρωση ενός `Tenant` έχει τους εξής περιορισμούς:

- Οι παρακάτω τιμές δεν επιτρέπεται να ενημερωθούν:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- Το `signUpDate` δεν επιτρέπεται να είναι στο μέλλον.
- Το `name` δεν επιτρέπεται να υπερβαίνει τους `200 χαρακτήρες`.
- Το `email` δεν επιτρέπεται να υπερβαίνει τους `300 χαρακτήρες`.
- Το `email` πρέπει να είναι μοναδικό σε όλους τους tenants του FastComments.com.
- Κατά τον ορισμό του `billingInfoValid` σε `true`, το `billingInfo` πρέπει να παρέχεται στο ίδιο request.
- Δεν επιτρέπεται να ενημερώσετε το `packageId` που σχετίζεται με τον δικό σας tenant.
- Δεν επιτρέπεται να ενημερώσετε το `paymentFrequency` που σχετίζεται με τον δικό σας tenant.
- Τα `allowedExtensionScripts` και `allowedExtensionDomains` δεν επιτρέπεται να έχουν περισσότερες από `100` εγγραφές το καθένα.
- Κάθε `uri` στα `allowedExtensionScripts` πρέπει να είναι το πλήρες `https` URL ενός script.
- Κάθε `uri` στα `allowedExtensionDomains` πρέπει να είναι ένα domain. Wildcards και δημόσια CDNs δεν γίνονται δεκτά. Δείτε το <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

Τα `allowedExtensionScripts` και `allowedExtensionDomains` αντικαθιστούν ολόκληρη τη λίστα, οπότε συμπεριλάβετε τις εγγραφές που θέλετε να διατηρήσετε. Στείλτε μια κενή λίστα για να τις αφαιρέσετε όλες.

[inline-code-attrs-start title = 'Παράδειγμα cURL για Tenant PATCH'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Παράδειγμα cURL για Tenant PATCH με Allowed Extensions'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Request του Tenant PATCH'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Response του Tenant PATCH'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    reason?: string
}
[inline-code-end]