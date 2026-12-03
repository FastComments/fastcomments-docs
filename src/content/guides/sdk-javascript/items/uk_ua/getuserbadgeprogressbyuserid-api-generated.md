## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| userId | string | Так |  |

## Відповідь

Повертає: [`APIGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад getUserBadgeProgressByUserId'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a34c8d4f7a4c92f3c4b1234';
const userId: string = 'user_8f3d21a9bc47';

const response: APIGetUserBadgeProgressResponse = await getUserBadgeProgressByUserId(tenantId, userId);

const status: APIStatus = response.status;
const progress: APIUserBadgeProgress = response.badgeProgress;

console.log(`Badge progress for user ${userId}: ${progress.badgesEarned} earned`);
console.log(`Request status: ${status.success}`);
[inline-code-end]