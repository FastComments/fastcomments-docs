[api-resource-header-start name = 'TenantUser'; route = 'PUT /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta permite reemplazar un único `TenantUser`.

Reemplazar un `TenantUser` tiene las siguientes restricciones:

- El `signUpDate` no puede estar en el futuro.
- El `locale` debe estar en la lista de [Configuraciones regionales compatibles](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1).
- El `username` debe ser único en todo FastComments.com. Si esto es un problema, sugerimos usar SSO en su lugar.
- El `email` debe ser único en todo FastComments.com. Si esto es un problema, sugerimos usar SSO en su lugar.
- No se puede actualizar el `tenantId` de un usuario.

Podemos reemplazar un `TenantUser` de la siguiente manera

[inline-code-attrs-start title = 'Ejemplo de cURL para reemplazar TenantUser'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PUT \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud de reemplazo de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutQueryParams {
    tenantId: string
    API_KEY: string
    /** When email or username is changed, you can set this to true to also update the user's comments. This will double the credit cost. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de reemplazo de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]