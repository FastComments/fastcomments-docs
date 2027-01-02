[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Esta ruta permite agregar un único `Tenant`.

La creación de un `Tenant` tiene las siguientes restricciones:

- Se requiere un `name`.
- Se requiere `domainConfiguration`.
- No se pueden proporcionar los siguientes valores al crear un `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- El `signUpDate` no puede estar en el futuro.
- El `name` no puede tener más de `200 caracteres`.
- El `email` no puede tener más de `300 caracteres`.
- El `email` debe ser único entre todos los tenants de FastComments.com.
- No puede crear tenants si el tenant padre no tiene un `TenantPackage` válido definido.
  - Si su tenant fue creado a través de FastComments.com, esto no debería ser un problema.
- No puede crear más tenants de los definidos en `maxWhiteLabeledTenants` en su paquete.
- Debe especificar el parámetro de consulta `tenantId`, que es el id de su `tenant padre` con la marca blanca habilitada.
- `allowedExtensionScripts` y `allowedExtensionDomains` no pueden tener más de `100` entradas cada uno.
- Cada `uri` en `allowedExtensionScripts` debe ser la URL `https` completa de un script.
- Cada `uri` en `allowedExtensionDomains` debe ser un dominio. No se aceptan comodines ni CDNs públicos. Consulte <a href="/guide-extensions.html#where-extensions-can-load-from">Desde dónde pueden cargar las extensiones</a>.

Podemos crear un `Tenant` con solo unos pocos parámetros:

[inline-code-attrs-start title = 'Ejemplo de cURL para crear un Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Estructura de la solicitud de creación de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de creación de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Incluido en caso de fallo. **/
    reason?: string
    tenant?: Tenant; // Devolvemos el tenant completo creado en caso de éxito.
}
[inline-code-end]