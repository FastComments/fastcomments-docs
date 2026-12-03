## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| id | string | Sí |  |

## Respuesta

Devuelve: [`APIGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getUserBadge'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2d4e8f9b1c2d3e4f5a6b7c';
const badgeId: string = 'badge-top-commenter-2024';

const response: APIGetUserBadgeResponse = await getUserBadge(tenantId, badgeId);

const badge: APIUserBadge = response.badge;
console.log(`Badge: ${badge.name}, awarded on ${badge.awardedDate}`);
[inline-code-end]