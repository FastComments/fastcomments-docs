[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Questo endpoint API fornisce la possibilità di aggiornare un `Tenant` tramite `id`.

L'aggiornamento di un `Tenant` presenta le seguenti restrizioni:

- I seguenti valori non possono essere aggiornati:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- La `signUpDate` non può essere nel futuro.
- Il `name` non può essere più lungo di `200 caratteri`.
- L'`email` non può essere più lunga di `300 caratteri`.
- L'`email` deve essere unica tra tutti i tenant di FastComments.com.
- Quando si imposta `billingInfoValid` su `true`, `billingInfo` deve essere fornito nella stessa richiesta.
- Non è possibile aggiornare il `packageId` associato al proprio tenant.
- Non è possibile aggiornare il `paymentFrequency` associato al proprio tenant.
- `allowedExtensionScripts` e `allowedExtensionDomains` non possono contenere più di `100` voci ciascuno.
- Ogni `uri` in `allowedExtensionScripts` deve essere l'URL `https` completo di uno script.
- Ogni `uri` in `allowedExtensionDomains` deve essere un dominio. Wildcard e CDN pubblici non sono accettati. Consulta <a href="/guide-extensions.html#where-extensions-can-load-from">Da Dove Le Estensioni Possono Caricare</a>.

`allowedExtensionScripts` e `allowedExtensionDomains` sostituiscono l'intera lista, quindi includi le voci che desideri mantenere. Invia una lista vuota per rimuoverle tutte.

[inline-code-attrs-start title = 'Esempio cURL di PATCH Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Esempio cURL di PATCH Tenant con Estensioni Consentite'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Richiesta PATCH Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Risposta PATCH Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di fallimento. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Incluso in caso di fallimento. **/
    reason?: string
}
[inline-code-end]