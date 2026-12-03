## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Svar

Returnerer: [`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCachedNotificationCountResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'getCachedNotificationCount Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const notificationId: string = 'viewer_7890';

const response: GetCachedNotificationCountResponse = await getCachedNotificationCount(tenantId, notificationId);
const notificationCount: APIUserNotificationCount = response.count;
const status: APIStatus = response.status;

console.log(`Unread notifications: ${notificationCount.count} for user ${notificationCount.userId}`);
[inline-code-end]