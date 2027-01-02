[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Ovaj API endpoint omogućuje ažuriranje `Tenant` objekta putem `id`.

Ažuriranje `Tenant` objekta ima sljedeća ograničenja:

- Sljedeće vrijednosti se ne mogu ažurirati:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` ne smije biti u budućnosti.
- `name` ne smije biti dulji od `200 znakova`.
- `email` ne smije biti dulji od `300 znakova`.
- `email` mora biti jedinstven među svim tenantima na FastComments.com.
- Prilikom postavljanja `billingInfoValid` na `true`, `billingInfo` mora biti dostavljen u istom zahtjevu.
- Ne možete ažurirati `packageId` povezan s vlastitim tenantom.
- Ne možete ažurirati `paymentFrequency` povezan s vlastitim tenantom.
- `allowedExtensionScripts` i `allowedExtensionDomains` ne smiju imati više od `100` unosa svaki.
- Svaki `uri` u `allowedExtensionScripts` mora biti potpuni `https` URL skripte.
- Svaki `uri` u `allowedExtensionDomains` mora biti domena. Džoker znakovi i javni CDN-ovi nisu prihvaćeni. Pogledajte <a href="/guide-extensions.html#where-extensions-can-load-from">Otkud se proširenja mogu učitavati</a>.

`allowedExtensionScripts` i `allowedExtensionDomains` zamjenjuju cijeli popis, stoga uključite unose koje želite zadržati. Pošaljite prazan popis za uklanjanje svih.

[inline-code-attrs-start title = 'Primjer Tenant PATCH cURL zahtjeva'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Primjer Tenant PATCH cURL zahtjeva za dopuštena proširenja'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Tenant PATCH zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Tenant PATCH odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]