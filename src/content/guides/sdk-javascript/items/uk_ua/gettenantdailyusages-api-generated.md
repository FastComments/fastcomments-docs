## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| yearNumber | number | Ні |  |
| monthNumber | number | Ні |  |
| dayNumber | number | Ні |  |
| skip | number | Ні |  |

## Відповідь

Повертає: [`GetTenantDailyUsagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantDailyUsagesResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад getTenantDailyUsages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: GetTenantDailyUsagesResponse = await getTenantDailyUsages(tenantId, 2024, 6, 15);

const status: APIStatus = response.status;
if (status === 'success') {
    const usages: APITenantDailyUsage[] = response.usages || [];
    usages.forEach((usage: APITenantDailyUsage) => {
        console.log(`Дата: ${usage.yearNumber}-${usage.monthNumber}-${usage.dayNumber}, Переглядів: ${usage.count}`);
    });
}

const paginated: GetTenantDailyUsagesResponse = await getTenantDailyUsages(tenantId, 2024, 6, undefined, 10);
[inline-code-end]