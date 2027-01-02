[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Ten route umożliwia dodanie pojedynczego `Tenant`.

Tworzenie `Tenant` podlega następującym ograniczeniom:

- Pole `name` jest wymagane.
- Pole `domainConfiguration` jest wymagane.
- Następujące wartości nie mogą być podane podczas tworzenia `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- Pole `signUpDate` nie może wskazywać daty w przyszłości.
- Pole `name` nie może być dłuższe niż `200 znaków`.
- Pole `email` nie może być dłuższe niż `300 znaków`.
- Pole `email` musi być unikalne wśród wszystkich tenantów FastComments.com.
- Nie możesz tworzyć tenantów, jeśli tenant nadrzędny nie ma zdefiniowanego poprawnego `TenantPackage`.
  - Jeśli Twój tenant został utworzony przez FastComments.com, nie powinno to stanowić problemu.
- Nie możesz utworzyć więcej tenantów niż zdefiniowano w `maxWhiteLabeledTenants` w Twoim pakiecie.
- Musisz określić parametr zapytania `tenantId`, który jest identyfikatorem Twojego `tenantu nadrzędnego` z włączonym white labelingiem.
- Pola `allowedExtensionScripts` i `allowedExtensionDomains` nie mogą zawierać więcej niż `100` wpisów każde.
- Każdy `uri` w `allowedExtensionScripts` musi być pełnym adresem URL skryptu z protokołem `https`.
- Każdy `uri` w `allowedExtensionDomains` musi być domeną. Symbole wieloznaczne i publiczne CDN nie są akceptowane. Zobacz <a href="/guide-extensions.html#where-extensions-can-load-from">Skąd mogą ładować się rozszerzenia</a>.

Możemy utworzyć `Tenant` za pomocą zaledwie kilku parametrów:

[inline-code-attrs-start title = 'Przykład cURL tworzenia tenanta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura żądania tworzenia tenanta'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi tworzenia tenanta'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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