## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Svar

Returnerer: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackageResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'getTenantPackage Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "507f1f77bcf86cd799439011";
const packageId: string = "pkg_100_monthly_professional";

const response: GetTenantPackageResponse = await getTenantPackage(tenantId, packageId);

const status: APIStatus = response.status;
const tenantPackage: APITenantPackage = response.tenantPackage;

console.log(`Package ${tenantPackage.name} for tenant status: ${status}`);
[inline-code-end]