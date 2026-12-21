[api-resource-header-start name = 'TenantUser'; route = 'PATCH /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta permite actualizar un único `TenantUser`.

Actualizar un `TenantUser` tiene las siguientes restricciones:

- El `signUpDate` no puede estar en el futuro.
- El `locale` debe estar en la lista de [Configuraciones regionales compatibles](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1).
- El `username` debe ser único en todo FastComments.com. Si esto es un problema, sugerimos usar SSO en su lugar.
- El `email` debe ser único en todo FastComments.com. Si esto es un problema, sugerimos usar SSO en su lugar.
- No se puede actualizar el `tenantId` de un usuario.

Podemos actualizar un `TenantUser` de la siguiente manera

[inline-code-attrs-start title = 'Ejemplo de cURL para actualizar TenantUser'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud de actualización de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** Cuando se cambia el email o el username, puedes establecer esto en true para actualizar también los comentarios del usuario. Esto duplicará el costo en créditos. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de actualización de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Incluido en caso de fallo. **/
    reason?: string
}
[inline-code-end]