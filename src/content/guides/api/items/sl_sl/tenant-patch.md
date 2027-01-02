[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Ta API končna točka omogoča posodobitev `Tenant` prek `id`.

Posodobitev `Tenant` ima naslednje omejitve:

- Naslednjih vrednosti ni mogoče posodobiti:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` ne sme biti v prihodnosti.
- `name` ne sme biti daljši od `200 znakov`.
- `email` ne sme biti daljši od `300 znakov`.
- `email` mora biti edinstven med vsemi najemniki na FastComments.com.
- Pri nastavljanju `billingInfoValid` na `true` je treba v istem zahtevku posredovati `billingInfo`.
- Ni mogoče posodobiti `packageId`, povezan z vašim lastnim najemnikom.
- Ni mogoče posodobiti `paymentFrequency`, povezan z vašim lastnim najemnikom.
- `allowedExtensionScripts` in `allowedExtensionDomains` ne smeta imeti več kot `100` vnosov vsak.
- Vsak `uri` v `allowedExtensionScripts` mora biti polni `https` URL skripte.
- Vsak `uri` v `allowedExtensionDomains` mora biti domena. Nadomestni znaki in javne CDN-je niso sprejeti. Glejte <a href="/guide-extensions.html#where-extensions-can-load-from">Od kod se lahko naložijo razširitve</a>.

`allowedExtensionScripts` in `allowedExtensionDomains` zamenjata celoten seznam, zato vključite vnose, ki jih želite obdržati. Pošljite prazen seznam, da jih odstranite vse.

[inline-code-attrs-start title = 'Primer cURL zahteve PATCH za Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Primer cURL zahteve PATCH za dovoljene razširitve Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve PATCH za Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora PATCH za Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]