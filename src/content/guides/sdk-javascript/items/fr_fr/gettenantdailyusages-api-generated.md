## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| yearNumber | number | Non |  |
| monthNumber | number | Non |  |
| dayNumber | number | Non |  |
| skip | number | Non |  |

## Réponse

Retourne : [`GetTenantDailyUsagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantDailyUsagesResponse.ts)

## Exemple

[inline-code-attrs-start title = 'Exemple de getTenantDailyUsages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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