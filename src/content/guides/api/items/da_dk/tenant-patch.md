[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Dette API-endpoint giver mulighed for at opdatere en `Tenant` via `id`.

Opdatering af en `Tenant` har følgende begrænsninger:

- Følgende værdier kan ikke opdateres:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` må ikke ligge i fremtiden.
- `name` må ikke være længere end `200 tegn`.
- `email` må ikke være længere end `300 tegn`.
- `email` skal være unik på tværs af alle FastComments.com-tenants.
- Når `billingInfoValid` sættes til `true`, skal `billingInfo` angives i samme forespørgsel.
- Du kan ikke opdatere `packageId` tilknyttet din egen tenant.
- Du kan ikke opdatere `paymentFrequency` tilknyttet din egen tenant.
- `allowedExtensionScripts` og `allowedExtensionDomains` må ikke have mere end `100` poster hver.
- Hver `uri` i `allowedExtensionScripts` skal være den fulde `https`-URL til et script.
- Hver `uri` i `allowedExtensionDomains` skal være et domæne. Wildcards og offentlige CDN'er accepteres ikke. Se <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

`allowedExtensionScripts` og `allowedExtensionDomains` erstatter hele listen, så medtag de poster, du vil beholde. Send en tom liste for at fjerne dem alle.

[inline-code-attrs-start title = 'Tenant PATCH cURL-eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH tilladte udvidelser cURL-eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]