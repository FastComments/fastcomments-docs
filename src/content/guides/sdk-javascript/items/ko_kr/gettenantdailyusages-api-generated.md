## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| yearNumber | number | 아니요 |  |
| monthNumber | number | 아니요 |  |
| dayNumber | number | 아니요 |  |
| skip | number | 아니요 |  |

## 응답

반환값: [`GetTenantDailyUsagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantDailyUsagesResponse.ts)

## 예제

[inline-code-attrs-start title = 'getTenantDailyUsages 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: GetTenantDailyUsagesResponse = await getTenantDailyUsages(tenantId, 2024, 6, 15);

const status: APIStatus = response.status;
if (status === 'success') {
    const usages: APITenantDailyUsage[] = response.usages || [];
    usages.forEach((usage: APITenantDailyUsage) => {
        console.log(`Date: ${usage.yearNumber}-${usage.monthNumber}-${usage.dayNumber}, Views: ${usage.count}`);
    });
}

const paginated: GetTenantDailyUsagesResponse = await getTenantDailyUsages(tenantId, 2024, 6, undefined, 10);
[inline-code-end]