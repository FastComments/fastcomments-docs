## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| yearNumber | number | No |  |
| monthNumber | number | No |  |
| dayNumber | number | No |  |
| skip | number | No |  |

## Risposta

Restituisce: [`GetTenantDailyUsagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantDailyUsagesResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di getTenantDailyUsages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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