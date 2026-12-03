## Parameters

| Name | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| yearNumber | number | Nee |  |
| monthNumber | number | Nee |  |
| dayNumber | number | Nee |  |
| skip | number | Nee |  |

## Response

Retourneert: [`GetTenantDailyUsagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantDailyUsagesResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'getTenantDailyUsages Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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