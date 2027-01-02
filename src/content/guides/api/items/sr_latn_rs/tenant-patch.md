[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Ovaj API endpoint omogućava ažuriranje `Tenant` objekta pomoću `id`.

Ažuriranje `Tenant` objekta ima sledeća ograničenja:

- Sledeće vrednosti se ne mogu ažurirati:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` ne sme biti u budućnosti.
- `name` ne sme biti duži od `200 znakova`.
- `email` ne sme biti duži od `300 znakova`.
- `email` mora biti jedinstven među svim tenantima na FastComments.com.
- Prilikom postavljanja `billingInfoValid` na `true`, `billingInfo` mora biti prosleđen u istom zahtevu.
- Ne možete ažurirati `packageId` povezan sa vašim sopstvenim tenantom.
- Ne možete ažurirati `paymentFrequency` povezan sa vašim sopstvenim tenantom.
- `allowedExtensionScripts` i `allowedExtensionDomains` ne smeju imati više od `100` unosa svaki.
- Svaki `uri` u `allowedExtensionScripts` mora biti kompletan `https` URL skripte.
- Svaki `uri` u `allowedExtensionDomains` mora biti domen. Džoker znakovi i javni CDN-ovi nisu prihvaćeni. Pogledajte <a href="/guide-extensions.html#where-extensions-can-load-from">Odakle ekstenzije mogu da se učitavaju</a>.

`allowedExtensionScripts` i `allowedExtensionDomains` zamenjuju celu listu, pa uključite unose koje želite da zadržite. Pošaljite praznu listu da biste ih uklonili sve.

[inline-code-attrs-start title = 'Primer cURL zahteva za Tenant PATCH'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Primer cURL zahteva za Tenant PATCH sa dozvoljenim ekstenzijama'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura Tenant PATCH zahteva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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