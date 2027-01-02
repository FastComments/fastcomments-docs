[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Цей API-ендпоінт надає можливість оновлювати `Tenant` за `id`.

Оновлення `Tenant` має такі обмеження:

- Наступні значення не можуть бути оновлені:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` не може бути в майбутньому.
- `name` не може бути довшим за `200 символів`.
- `email` не може бути довшим за `300 символів`.
- `email` має бути унікальним серед усіх орендарів FastComments.com.
- Під час встановлення `billingInfoValid` у `true`, `billingInfo` має бути надано в тому самому запиті.
- Ви не можете оновити `packageId`, пов'язаний з вашим власним орендарем.
- Ви не можете оновити `paymentFrequency`, пов'язаний з вашим власним орендарем.
- `allowedExtensionScripts` та `allowedExtensionDomains` не можуть містити більше ніж `100` записів кожен.
- Кожен `uri` у `allowedExtensionScripts` має бути повною `https` URL-адресою скрипту.
- Кожен `uri` у `allowedExtensionDomains` має бути доменом. Підстановочні символи та публічні CDN не приймаються. Дивіться <a href="/guide-extensions.html#where-extensions-can-load-from">Звідки можуть завантажуватися розширення</a>.

`allowedExtensionScripts` та `allowedExtensionDomains` замінюють весь список, тому включіть записи, які ви хочете зберегти. Надішліть порожній список, щоб видалити їх усі.

[inline-code-attrs-start title = 'Приклад cURL-запиту PATCH для Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Приклад cURL-запиту PATCH для дозволених розширень Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту PATCH для Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді PATCH для Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]