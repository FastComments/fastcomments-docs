[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Этот маршрут предоставляет возможность добавить один `Tenant`.

Создание `Tenant` имеет следующие ограничения:

- Требуется `name`.
- Требуется `domainConfiguration`.
- Следующие значения нельзя указывать при создании `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` не может быть в будущем.
- `name` не может быть длиннее `200 символов`.
- `email` не может быть длиннее `300 символов`.
- `email` должен быть уникальным среди всех тенантов FastComments.com.
- Вы не можете создавать тенантов, если у родительского тенанта не определён действительный `TenantPackage`.
  - Если ваш тенант был создан через FastComments.com, это не должно быть проблемой.
- Вы не можете создать больше тенантов, чем указано в `maxWhiteLabeledTenants` в вашем пакете.
- Вы должны указать параметр запроса `tenantId`, который является id вашего `родительского тенанта` с включённым white labeling.
- `allowedExtensionScripts` и `allowedExtensionDomains` не могут содержать более `100` записей каждая.
- Каждый `uri` в `allowedExtensionScripts` должен быть полным `https` URL скрипта.
- Каждый `uri` в `allowedExtensionDomains` должен быть доменом. Подстановочные знаки и публичные CDN не принимаются. См. <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

Мы можем создать `Tenant` всего с несколькими параметрами:

[inline-code-attrs-start title = 'Пример создания Tenant через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура запроса создания Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа создания Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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