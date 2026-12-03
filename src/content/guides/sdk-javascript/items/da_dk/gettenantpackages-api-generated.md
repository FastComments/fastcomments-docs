## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| skip | number | Nej |  |

## Svar

Returnerer: [`GetTenantPackagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackagesResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'getTenantPackages Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1b2c3d4e5f678901234567';
const skip: number = 0;

const response: GetTenantPackagesResponse = await getTenantPackages(tenantId, skip);

const status: APIStatus = response.status;
const firstPackage: APITenantPackage = response.packages[0];

console.log(`Status: ${status.code}`);
console.log(`Package name: ${firstPackage.name}, monthly price: ${firstPackage.priceMonthlyCents}`);
[inline-code-end]