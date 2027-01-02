[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Ova ruta omogućava dodavanje jednog `Tenant`-a.

Kreiranje `Tenant`-a ima sledeća ograničenja:

- `name` je obavezan.
- `domainConfiguration` je obavezan.
- Sledeće vrednosti ne smeju biti prosleđene prilikom kreiranja `Tenant`-a:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` ne sme biti u budućnosti.
- `name` ne sme biti duži od `200 znakova`.
- `email` ne sme biti duži od `300 znakova`.
- `email` mora biti jedinstven u svim tenantima na FastComments.com.
- Ne možete kreirati tenante ako roditeljski tenant nema definisan validan `TenantPackage`.
  - Ako je vaš tenant kreiran preko FastComments.com, ovo ne bi trebalo da bude problem.
- Ne možete kreirati više tenanata nego što je definisano pod `maxWhiteLabeledTenants` u vašem paketu.
- Morate navesti `tenantId` query parametar, koji je id vašeg `parent tenant`-a sa omogućenim white labeling-om.
- `allowedExtensionScripts` i `allowedExtensionDomains` ne smeju imati više od `100` unosa svaki.
- Svaki `uri` u `allowedExtensionScripts` mora biti kompletan `https` URL skripte.
- Svaki `uri` u `allowedExtensionDomains` mora biti domen. Džoker znakovi i javni CDN-ovi nisu prihvaćeni. Pogledajte <a href="/guide-extensions.html#where-extensions-can-load-from">Odakle Ekstenzije Mogu da Učitavaju</a>.

Možemo kreirati `Tenant` sa samo nekoliko parametara:

[inline-code-attrs-start title = 'Primer cURL zahteva za kreiranje Tenant-a'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura zahteva za kreiranje Tenant-a'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za kreiranje Tenant-a'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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