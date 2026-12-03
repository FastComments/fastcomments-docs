## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| skip | number | No |  |

## Respuesta

Devuelve: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUsersResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getTenantUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

// Llamar solo con el parámetro requerido
const response: GetTenantUsersResponse = await getTenantUsers(tenantId);

// Llamar con el parámetro opcional skip
const paginatedResponse: GetTenantUsersResponse = await getTenantUsers(tenantId, 10);

console.log(`Fetched ${paginatedResponse.users?.length ?? 0} tenant users`);
[inline-code-end]