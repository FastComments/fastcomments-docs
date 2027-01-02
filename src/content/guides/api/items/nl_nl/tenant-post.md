[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Deze route biedt de mogelijkheid om een enkele `Tenant` toe te voegen.

Het aanmaken van een `Tenant` heeft de volgende beperkingen:

- Een `name` is verplicht.
- `domainConfiguration` is verplicht.
- De volgende waarden mogen niet worden opgegeven bij het aanmaken van een `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- De `signUpDate` mag niet in de toekomst liggen.
- De `name` mag niet langer zijn dan `200 tekens`.
- De `email` mag niet langer zijn dan `300 tekens`.
- De `email` moet uniek zijn over alle tenants van FastComments.com.
- U kunt geen tenants aanmaken als de parent tenant geen geldige `TenantPackage` heeft gedefinieerd.
  - Als uw tenant via FastComments.com is aangemaakt, zou dit geen probleem moeten zijn.
- U kunt niet meer tenants aanmaken dan gedefinieerd onder `maxWhiteLabeledTenants` in uw pakket.
- U moet de query parameter `tenantId` opgeven, wat de id is van uw `parent tenant` met white labeling ingeschakeld.
- `allowedExtensionScripts` en `allowedExtensionDomains` mogen niet meer dan `100` items elk bevatten.
- Elke `uri` in `allowedExtensionScripts` moet de volledige `https` URL van een script zijn.
- Elke `uri` in `allowedExtensionDomains` moet een domein zijn. Wildcards en publieke CDN's worden niet geaccepteerd. Zie <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

We kunnen een `Tenant` aanmaken met slechts enkele parameters:

[inline-code-attrs-start title = 'Tenant Aanmaken cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Tenant Aanmaken Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant Aanmaken Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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