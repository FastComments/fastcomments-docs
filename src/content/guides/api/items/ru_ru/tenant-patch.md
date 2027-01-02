[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Этот API-эндпоинт предоставляет возможность обновления `Tenant` по `id`.

Обновление `Tenant` имеет следующие ограничения:

- Следующие значения не могут быть обновлены:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` не может быть в будущем.
- `name` не может быть длиннее `200 символов`.
- `email` не может быть длиннее `300 символов`.
- `email` должен быть уникальным среди всех тенантов FastComments.com.
- При установке `billingInfoValid` в `true`, `billingInfo` должно быть передано в том же запросе.
- Вы не можете обновить `packageId`, связанный с вашим собственным тенантом.
- Вы не можете обновить `paymentFrequency`, связанный с вашим собственным тенантом.
- `allowedExtensionScripts` и `allowedExtensionDomains` не могут содержать более `100` записей каждая.
- Каждый `uri` в `allowedExtensionScripts` должен быть полным `https` URL скрипта.
- Каждый `uri` в `allowedExtensionDomains` должен быть доменом. Подстановочные знаки и публичные CDN не принимаются. См. <a href="/guide-extensions.html#where-extensions-can-load-from">Откуда могут загружаться расширения</a>.

`allowedExtensionScripts` и `allowedExtensionDomains` заменяют весь список целиком, поэтому включите записи, которые вы хотите сохранить. Отправьте пустой список, чтобы удалить их все.

[inline-code-attrs-start title = 'Пример cURL-запроса PATCH для Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Пример cURL-запроса PATCH для разрешённых расширений Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса PATCH для Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа PATCH для Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]