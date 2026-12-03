## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| id | string | Sì |  |

## Risposta

Restituisce: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackageResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di getTenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "507f1f77bcf86cd799439011";
const packageId: string = "pkg_100_monthly_professional";

const response: GetTenantPackageResponse = await getTenantPackage(tenantId, packageId);

const status: APIStatus = response.status;
const tenantPackage: APITenantPackage = response.tenantPackage;

console.log(`Package ${tenantPackage.name} for tenant status: ${status}`);
[inline-code-end]