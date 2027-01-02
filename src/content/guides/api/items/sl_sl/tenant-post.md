[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Ta ruta omogoča dodajanje posameznega `Tenant`.

Ustvarjanje `Tenant` ima naslednje omejitve:

- `name` je obvezen.
- `domainConfiguration` je obvezen.
- Naslednjih vrednosti ni mogoče podati pri ustvarjanju `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` ne sme biti v prihodnosti.
- `name` ne sme biti daljši od `200 znakov`.
- `email` ne sme biti daljši od `300 znakov`.
- `email` mora biti enkraten med vsemi najemniki na FastComments.com.
- Najemnikov ni mogoče ustvariti, če starševski najemnik nima definiranega veljavnega `TenantPackage`.
  - Če je bil vaš najemnik ustvarjen prek FastComments.com, to ne bi smelo biti težava.
- Ne morete ustvariti več najemnikov, kot je določeno pod `maxWhiteLabeledTenants` v vašem paketu.
- Morate navesti parameter poizvedbe `tenantId`, ki je id vašega `starševskega najemnika` z omogočenim white labeling.
- `allowedExtensionScripts` in `allowedExtensionDomains` ne smeta imeti več kot `100` vnosov vsak.
- Vsak `uri` v `allowedExtensionScripts` mora biti polni `https` URL skripte.
- Vsak `uri` v `allowedExtensionDomains` mora biti domena. Nadomestni znaki in javni CDN-ji niso sprejeti. Glejte <a href="/guide-extensions.html#where-extensions-can-load-from">Od kod se lahko naložijo razširitve</a>.

`Tenant` lahko ustvarimo le s nekaj parametri:

[inline-code-attrs-start title = 'Primer cURL zahteve za ustvarjanje najemnika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura zahteve za ustvarjanje najemnika'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora na ustvarjanje najemnika'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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