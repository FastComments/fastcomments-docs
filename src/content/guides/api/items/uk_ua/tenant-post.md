[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Цей маршрут надає можливість додати один `Tenant`.

Створення `Tenant` має такі обмеження:

- Потрібно вказати `name`.
- `domainConfiguration` є обов'язковим.
- Під час створення `Tenant` не можна передавати такі значення:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` не може бути в майбутньому.
- `name` не може бути довшим за `200 символів`.
- `email` не може бути довшим за `300 символів`.
- `email` має бути унікальним серед усіх орендарів FastComments.com.
- Ви не можете створювати орендарів, якщо у батьківського орендаря не визначено дійсний `TenantPackage`.
  - Якщо ваш орендар було створено через FastComments.com, це не повинно бути проблемою.
- Ви не можете створити більше орендарів, ніж визначено у `maxWhiteLabeledTenants` у вашому пакеті.
- Ви маєте вказати параметр запиту `tenantId`, який є ідентифікатором вашого `батьківського орендаря` з увімкненим white labeling.
- `allowedExtensionScripts` та `allowedExtensionDomains` не можуть містити більше ніж `100` записів кожен.
- Кожен `uri` у `allowedExtensionScripts` має бути повним `https` URL скрипту.
- Кожен `uri` у `allowedExtensionDomains` має бути доменом. Підстановочні символи та публічні CDN не приймаються. Дивіться <a href="/guide-extensions.html#where-extensions-can-load-from">Звідки можуть завантажуватися розширення</a>.

Ми можемо створити `Tenant` лише з кількома параметрами:

[inline-code-attrs-start title = 'Приклад створення Tenant через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура запиту створення Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді створення Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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