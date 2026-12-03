## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| id | string | Так |  |

## Відповідь

Повертає: [`GetUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetUserResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад getUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const userId: string = 'user_789';

const response: GetUserResponse = await getUser(tenantId, userId);

const status: APIStatus = response.status;
const user: APIUser = response.user;

console.log(`Fetched user ${user.name} with status ${status}`);
[inline-code-end]