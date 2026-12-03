## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 回應

回傳:[`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCachedNotificationCountResponse.ts)

## 範例

[inline-code-attrs-start title = 'getCachedNotificationCount 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const notificationId: string = 'viewer_7890';

const response: GetCachedNotificationCountResponse = await getCachedNotificationCount(tenantId, notificationId);
const notificationCount: APIUserNotificationCount = response.count;
const status: APIStatus = response.status;

console.log(`Unread notifications: ${notificationCount.count} for user ${notificationCount.userId}`);
[inline-code-end]