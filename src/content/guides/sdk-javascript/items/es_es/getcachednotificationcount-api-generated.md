## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| tenantId | string | Sí |  |
| id | string | Sí |  |

## Respuesta

Devuelve: [`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCachedNotificationCountResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getCachedNotificationCount'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const notificationId: string = 'viewer_7890';

const response: GetCachedNotificationCountResponse = await getCachedNotificationCount(tenantId, notificationId);
const notificationCount: APIUserNotificationCount = response.count;
const status: APIStatus = response.status;

console.log(`Unread notifications: ${notificationCount.count} for user ${notificationCount.userId}`);
[inline-code-end]