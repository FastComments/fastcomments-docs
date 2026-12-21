[api-resource-header-start name = 'SSOUser'; route = 'PUT /api/v1/sso-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta permite actualizar un único usuario SSO.

[inline-code-attrs-start title = 'Ejemplo de cURL de actualización de SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PUT \
  --url 'https://fastcomments.com/api/v1/sso-users/my-user-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"username": "fordperfect",
	"displayName": "Ford Perfect",
	"email": "fordperfect@galaxy.com",
    "groupIds": ["some-optional-group-id"]
}'
[inline-code-end]

En este ejemplo especificamos `groupIds` para el control de acceso, pero esto es opcional.

[inline-code-attrs-start title = 'Estructura de la solicitud de actualización de SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUserPutQueryParams {
    tenantId: string
    API_KEY: string
    /** Cuando se cambia el email o el nombre de usuario, puedes establecer esto en true para actualizar también los comentarios del usuario. Esto duplicará el coste de créditos. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de actualización de SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUserPutResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'empty-request' | 'invalid-input' | 'missing-id' | 'user-exists'
    /** Incluido en caso de fallo. **/
    reason?: string
    user?: SSOUser; // Devolvemos el usuario actualizado en caso de éxito.
}
[inline-code-end]