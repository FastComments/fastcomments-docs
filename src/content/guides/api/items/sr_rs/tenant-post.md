[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Ова рута омогућава додавање једног `Tenant`.

Креирање `Tenant`-а има следећа ограничења:

- `name` је обавезан.
- `domainConfiguration` је обавезан.
- Следеће вредности не смеју бити прослеђене приликом креирања `Tenant`-а:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` не сме бити у будућности.
- `name` не сме бити дужи од `200 characters`.
- `email` не сме бити дужи од `300 characters`.
- `email` мора бити јединствен међу свим tenant-овима на FastComments.com.
- Не можете креирати tenant-ове ако родитељски tenant нема дефинисан важећи `TenantPackage`.
  - Ако је ваш tenant креиран преко FastComments.com, ово не би требало да буде проблем.
- Не можете креирати више tenant-ова него што је дефинисано под `maxWhiteLabeledTenants` у вашем пакету.
- Морате навести `tenantId` query параметар, који представља id вашег `parent tenant`-а са омогућеним white labeling-ом.
- `allowedExtensionScripts` и `allowedExtensionDomains` не смеју имати више од `100` уноса сваки.
- Сваки `uri` у `allowedExtensionScripts` мора бити пуна `https` URL адреса скрипте.
- Сваки `uri` у `allowedExtensionDomains` мора бити домен. Џокери и јавни CDN-ови нису прихваћени. Погледајте <a href="/guide-extensions.html#where-extensions-can-load-from">Одакле екстензије могу да учитавају</a>.

Можемо креирати `Tenant` са само неколико параметара:

[inline-code-attrs-start title = 'Пример cURL захтева за креирање Tenant-а'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура захтева за креирање Tenant-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за креирање Tenant-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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