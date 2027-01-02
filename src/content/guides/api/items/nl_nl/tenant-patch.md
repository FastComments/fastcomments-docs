[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Dit API-endpoint biedt de mogelijkheid om een `Tenant` bij te werken via `id`.

Het bijwerken van een `Tenant` heeft de volgende beperkingen:

- De volgende waarden mogen niet worden bijgewerkt:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- De `signUpDate` mag niet in de toekomst liggen.
- De `name` mag niet langer zijn dan `200 tekens`.
- De `email` mag niet langer zijn dan `300 tekens`.
- De `email` moet uniek zijn over alle tenants van FastComments.com.
- Bij het instellen van `billingInfoValid` op `true`, moet `billingInfo` in dezelfde aanvraag worden meegeleverd.
- Je mag de `packageId` die aan je eigen tenant is gekoppeld niet bijwerken.
- Je mag de `paymentFrequency` die aan je eigen tenant is gekoppeld niet bijwerken.
- `allowedExtensionScripts` en `allowedExtensionDomains` mogen niet meer dan `100` items elk bevatten.
- Elke `uri` in `allowedExtensionScripts` moet de volledige `https`-URL van een script zijn.
- Elke `uri` in `allowedExtensionDomains` moet een domein zijn. Wildcards en publieke CDN's worden niet geaccepteerd. Zie <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

`allowedExtensionScripts` en `allowedExtensionDomains` vervangen de volledige lijst, dus neem de items op die je wilt behouden. Stuur een lege lijst om ze allemaal te verwijderen.

[inline-code-attrs-start title = 'Tenant PATCH cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH Toegestane Extensies cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH Aanvraagstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH Antwoordstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]