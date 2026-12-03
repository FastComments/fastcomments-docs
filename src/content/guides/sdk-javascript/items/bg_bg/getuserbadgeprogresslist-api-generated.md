## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| userId | string | Не |  |
| limit | number | Не |  |
| skip | number | Не |  |

## Отговор

Връща: [`APIGetUserBadgeProgressListResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressListResponse.ts)

## Пример

[inline-code-attrs-start title = 'Пример за getUserBadgeProgressList'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: APIGetUserBadgeProgressListResponse = await getUserBadgeProgressList(
  tenantId,
  {
    limit: 25,
    skip: 0
  }
);

const status: APIStatus = response.status;
const badgeProgress: APIUserBadgeProgress[] = response.badgeProgress ?? [];

console.log(`Извлечени са ${badgeProgress.length} записа за напредък на значки със статус: ${status.success}`);
[inline-code-end]