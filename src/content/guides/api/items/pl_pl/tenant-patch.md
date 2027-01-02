[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Ten punkt końcowy API umożliwia aktualizację `Tenant` (najemcy) według `id`.

Aktualizacja `Tenant` podlega następującym ograniczeniom:

- Następujące wartości nie mogą być aktualizowane:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` nie może być datą z przyszłości.
- `name` nie może być dłuższe niż `200 znaków`.
- `email` nie może być dłuższe niż `300 znaków`.
- `email` musi być unikalny wśród wszystkich najemców FastComments.com.
- Przy ustawianiu `billingInfoValid` na `true`, `billingInfo` musi zostać przekazane w tym samym żądaniu.
- Nie można aktualizować `packageId` powiązanego z własnym najemcą.
- Nie można aktualizować `paymentFrequency` powiązanego z własnym najemcą.
- `allowedExtensionScripts` i `allowedExtensionDomains` nie mogą zawierać więcej niż `100` wpisów każdy.
- Każdy `uri` w `allowedExtensionScripts` musi być pełnym adresem URL skryptu z protokołem `https`.
- Każdy `uri` w `allowedExtensionDomains` musi być domeną. Symbole wieloznaczne i publiczne CDN nie są akceptowane. Zobacz <a href="/guide-extensions.html#where-extensions-can-load-from">Skąd mogą ładować się rozszerzenia</a>.

`allowedExtensionScripts` i `allowedExtensionDomains` zastępują całą listę, więc dołącz wpisy, które chcesz zachować. Wyślij pustą listę, aby usunąć wszystkie.

[inline-code-attrs-start title = 'Przykład cURL PATCH dla Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Przykład cURL PATCH dla Tenant - dozwolone rozszerzenia'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania PATCH dla Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi PATCH dla Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Dołączane w przypadku błędu. **/
    reason?: string
}
[inline-code-end]