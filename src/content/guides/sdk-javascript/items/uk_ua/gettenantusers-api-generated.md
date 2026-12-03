## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| skip | number | Ні |  |

## Відповідь

Повертає: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUsersResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад getTenantUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

// Виклик лише з обов'язковим параметром
const response: GetTenantUsersResponse = await getTenantUsers(tenantId);

// Виклик з необов'язковим параметром skip
const paginatedResponse: GetTenantUsersResponse = await getTenantUsers(tenantId, 10);

console.log(`Fetched ${paginatedResponse.users?.length ?? 0} tenant users`);
[inline-code-end]