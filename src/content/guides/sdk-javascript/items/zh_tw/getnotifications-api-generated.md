## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| userId | string | 否 |  |
| urlId | string | 否 |  |
| fromCommentId | string | 否 |  |
| viewed | boolean | 否 |  |
| type | string | 否 |  |
| skip | number | 否 |  |

## 回應

回傳:[`GetNotificationsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetNotificationsResponse.ts)

## 範例

[inline-code-attrs-start title = 'getNotifications 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd2b9d35b01234c98765';

const response: GetNotificationsResponse = await getNotifications(tenantId, 'user_abc123', 'https://example.com/blog/post-1', undefined, false, 'reply', 10);

const notifications: APIUserNotification[] = response.notifications;
const status: APIStatus = response.status;

for (const notification of notifications) {
  const objectType: NotificationObjectType = notification.objectType;
  const type: NotificationType = notification.type;
  console.log(`${type} notification on ${objectType}: ${notification.commentHTML ?? ''}`);
}
[inline-code-end]