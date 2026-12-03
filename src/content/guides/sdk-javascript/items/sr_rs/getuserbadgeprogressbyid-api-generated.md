## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| id | string | Да |  |

## Одговор

Враћа: [`APIGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressResponse.ts)

## Пример

[inline-code-attrs-start title = 'Пример за getUserBadgeProgressById'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a3a5f8a6c1a2b3c4d5e6f7a';

async function run(): Promise<void> {
  const response: APIGetUserBadgeProgressResponse = await getUserBadgeProgressById(tenantId, 'user-9f8e7d6c');

  const status: APIStatus = response.status;
  const progress: APIUserBadgeProgress = response.userBadgeProgress;

  console.log(`Напредак значке преузет са статусом ${status.code}: ${progress.badgeCount} освојених значки`);
}

void run();
[inline-code-end]