[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Este endpoint de la API proporciona la capacidad de actualizar un `Tenant` por `id`.

Actualizar un `Tenant` tiene las siguientes restricciones:

- Los siguientes valores no pueden actualizarse:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- El `signUpDate` no puede estar en el futuro.
- El `name` no puede tener más de `200 caracteres`.
- El `email` no puede tener más de `300 caracteres`.
- El `email` debe ser único entre todos los tenants de FastComments.com.
- Al establecer `billingInfoValid` en `true`, se debe proporcionar `billingInfo` en la misma solicitud.
- No se puede actualizar el `packageId` asociado a su propio tenant.
- No se puede actualizar el `paymentFrequency` asociado a su propio tenant.
- `allowedExtensionScripts` y `allowedExtensionDomains` no pueden tener más de `100` entradas cada uno.
- Cada `uri` en `allowedExtensionScripts` debe ser la URL `https` completa de un script.
- Cada `uri` en `allowedExtensionDomains` debe ser un dominio. No se aceptan comodines ni CDNs públicos. Consulte <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

`allowedExtensionScripts` y `allowedExtensionDomains` reemplazan toda la lista, así que incluya las entradas que desee conservar. Envíe una lista vacía para eliminarlas todas.

[inline-code-attrs-start title = 'Ejemplo de cURL para PATCH de Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Ejemplo de cURL para PATCH de Extensiones Permitidas de Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Solicitud PATCH de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Respuesta PATCH de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Incluido en caso de fallo. **/
    reason?: string
}
[inline-code-end]