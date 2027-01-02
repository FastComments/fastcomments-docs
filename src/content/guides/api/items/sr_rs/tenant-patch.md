[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Овај API крајњи тачка омогућава ажурирање `Tenant` објекта преко `id`.

Ажурирање `Tenant` објекта има следећа ограничења:

- Следеће вредности не смеју бити ажуриране:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` не сме бити у будућности.
- `name` не сме бити дужи од `200 characters`.
- `email` не сме бити дужи од `300 characters`.
- `email` мора бити јединствен за све закупце на FastComments.com.
- Када постављате `billingInfoValid` на `true`, `billingInfo` мора бити достављен у истом захтеву.
- Не смејте ажурирати `packageId` повезан са вашим сопственим закупцем.
- Не смејте ажурирати `paymentFrequency` повезан са вашим сопственим закупцем.
- `allowedExtensionScripts` и `allowedExtensionDomains` не смеју имати више од `100` уноса сваки.
- Сваки `uri` у `allowedExtensionScripts` мора бити пун `https` URL скрипте.
- Сваки `uri` у `allowedExtensionDomains` мора бити домен. Џокери и јавни CDN-ови нису прихваћени. Погледајте <a href="/guide-extensions.html#where-extensions-can-load-from">Одакле екстензије могу да се учитавају</a>.

`allowedExtensionScripts` и `allowedExtensionDomains` замењују целу листу, тако да укључите уносе које желите да задржите. Пошаљите празну листу да бисте уклонили све.

[inline-code-attrs-start title = 'Пример cURL захтева за Tenant PATCH'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Пример cURL захтева за Tenant PATCH са дозвољеним екстензијама'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура Tenant PATCH захтева'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура Tenant PATCH одговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]