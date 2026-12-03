## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| skip | number | Нет |  |

## Ответ

Возвращает: [`GetTenantPackagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackagesResponse.ts)

## Пример

[inline-code-attrs-start title = 'Пример getTenantPackages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1b2c3d4e5f678901234567';
const skip: number = 0;

const response: GetTenantPackagesResponse = await getTenantPackages(tenantId, skip);

const status: APIStatus = response.status;
const firstPackage: APITenantPackage = response.packages[0];

console.log(`Status: ${status.code}`);
console.log(`Package name: ${firstPackage.name}, monthly price: ${firstPackage.priceMonthlyCents}`);
[inline-code-end]