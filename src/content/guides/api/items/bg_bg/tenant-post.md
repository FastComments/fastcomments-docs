[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Този маршрут предоставя възможност за добавяне на един `Tenant`.

Създаването на `Tenant` има следните ограничения:

- Изисква се `name`.
- Изисква се `domainConfiguration`.
- Следните стойности не могат да бъдат подавани при създаване на `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` не може да бъде в бъдещето.
- `name` не може да бъде по-дълъг от `200 characters`.
- `email` не може да бъде по-дълъг от `300 characters`.
- `email` трябва да е уникален за всички tenants в FastComments.com.
- Не можете да създавате tenants, ако родителският tenant няма дефиниран валиден `TenantPackage`.
  - Ако вашият tenant е създаден чрез FastComments.com, това не би трябвало да е проблем.
- Не можете да създавате повече tenants, отколкото е дефинирано в `maxWhiteLabeledTenants` във вашия пакет.
- Трябва да посочите query параметъра `tenantId`, който е идентификаторът на вашия `parent tenant` с активирано white labeling.
- `allowedExtensionScripts` и `allowedExtensionDomains` не могат да имат повече от `100` записа всеки.
- Всеки `uri` в `allowedExtensionScripts` трябва да е пълният `https` URL на скрипт.
- Всеки `uri` в `allowedExtensionDomains` трябва да е домейн. Заместващи символи и публични CDN не се приемат. Вижте <a href="/guide-extensions.html#where-extensions-can-load-from">Откъде могат да се зареждат разширения</a>.

Можем да създадем `Tenant` само с няколко параметъра:

[inline-code-attrs-start title = 'Пример за създаване на Tenant с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура на заявката за създаване на Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора при създаване на Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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