## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| userId | string | לא |  |
| urlId | string | לא |  |
| fromCommentId | string | לא |  |
| viewed | boolean | לא |  |
| type | string | לא |  |
| skip | number | לא |  |

## תשובה

מחזיר: [`GetNotificationsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetNotificationsResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getNotifications'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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