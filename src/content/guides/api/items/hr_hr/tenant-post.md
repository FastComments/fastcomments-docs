[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Ova ruta omogućuje dodavanje jednog `Tenant`.

Stvaranje `Tenant` ima sljedeća ograničenja:

- `name` je obavezan.
- `domainConfiguration` je obavezan.
- Sljedeće vrijednosti ne smiju se navesti prilikom stvaranja `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` ne smije biti u budućnosti.
- `name` ne smije biti duži od `200 znakova`.
- `email` ne smije biti duži od `300 znakova`.
- `email` mora biti jedinstven među svim tenantima na FastComments.com.
- Ne možete stvarati tenante ako nadređeni tenant nema definiran valjani `TenantPackage`.
  - Ako je vaš tenant stvoren putem FastComments.com, to ne bi trebao biti problem.
- Ne možete stvoriti više tenanata nego što je definirano pod `maxWhiteLabeledTenants` u vašem paketu.
- Morate navesti `tenantId` query parametar, koji je id vašeg `parent tenant` s omogućenim white labelingom.
- `allowedExtensionScripts` i `allowedExtensionDomains` ne smiju imati više od `100` unosa svaki.
- Svaki `uri` u `allowedExtensionScripts` mora biti potpuni `https` URL skripte.
- Svaki `uri` u `allowedExtensionDomains` mora biti domena. Wildcardovi i javni CDN-ovi nisu prihvaćeni. Pogledajte <a href="/guide-extensions.html#where-extensions-can-load-from">Odakle se proširenja mogu učitavati</a>.

Možemo stvoriti `Tenant` sa samo nekoliko parametara:

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za stvaranje Tenanta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura zahtjeva za stvaranje Tenanta'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za stvaranje Tenanta'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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