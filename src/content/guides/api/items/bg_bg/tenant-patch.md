[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Този API крайна точка предоставя възможност за обновяване на `Tenant` по `id`.

Обновяването на `Tenant` има следните ограничения:

- Следните стойности не могат да бъдат обновявани:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` не може да бъде в бъдещето.
- `name` не може да бъде по-дълго от `200 символа`.
- `email` не може да бъде по-дълъг от `300 символа`.
- `email` трябва да е уникален за всички tenants в FastComments.com.
- Когато задавате `billingInfoValid` на `true`, `billingInfo` трябва да бъде предоставен в същата заявка.
- Не можете да обновите `packageId`, свързан с вашия собствен tenant.
- Не можете да обновите `paymentFrequency`, свързан с вашия собствен tenant.
- `allowedExtensionScripts` и `allowedExtensionDomains` не могат да имат повече от `100` записа всеки.
- Всеки `uri` в `allowedExtensionScripts` трябва да бъде пълният `https` URL на скрипт.
- Всеки `uri` в `allowedExtensionDomains` трябва да бъде домейн. Заместващи символи и публични CDN-и не се приемат. Вижте <a href="/guide-extensions.html#where-extensions-can-load-from">Откъде могат да се зареждат разширения</a>.

`allowedExtensionScripts` и `allowedExtensionDomains` заменят целия списък, затова включете записите, които искате да запазите. Изпратете празен списък, за да ги премахнете всички.

[inline-code-attrs-start title = 'Пример за Tenant PATCH cURL заявка'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Пример за Tenant PATCH cURL заявка за разрешени разширения'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на Tenant PATCH заявката'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на Tenant PATCH отговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]