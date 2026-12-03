## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| id | string | Sí |  |

## Respuesta

Devuelve: [`GetSSOUserByIdAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUserByIdAPIResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getSSOUserById'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123456';
const ssoUserId: string = 'user_98765';

const response: GetSSOUserByIdAPIResponse = await getSSOUserById(tenantId, ssoUserId);

const user: APISSOUser | undefined = response.user;
if (user) {
  console.log(`SSO user email: ${user.email}`);
}
[inline-code-end]