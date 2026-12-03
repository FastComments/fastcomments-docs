## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| id | string | はい |  |

## レスポンス

戻り値: [`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCachedNotificationCountResponse.ts)

## 例

[inline-code-attrs-start title = 'getCachedNotificationCount の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const notificationId: string = 'viewer_7890';

const response: GetCachedNotificationCountResponse = await getCachedNotificationCount(tenantId, notificationId);
const notificationCount: APIUserNotificationCount = response.count;
const status: APIStatus = response.status;

console.log(`未読通知: ${notificationCount.count} 件 (ユーザー ${notificationCount.userId})`);
[inline-code-end]