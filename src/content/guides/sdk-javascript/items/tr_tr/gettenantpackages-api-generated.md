## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| skip | number | Hayır |  |

## Yanıt

Döndürür: [`GetTenantPackagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackagesResponse.ts)

## Örnek

[inline-code-attrs-start title = 'getTenantPackages Örneği'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1b2c3d4e5f678901234567';
const skip: number = 0;

const response: GetTenantPackagesResponse = await getTenantPackages(tenantId, skip);

const status: APIStatus = response.status;
const firstPackage: APITenantPackage = response.packages[0];

console.log(`Durum: ${status.code}`);
console.log(`Paket adı: ${firstPackage.name}, aylık fiyat: ${firstPackage.priceMonthlyCents}`);
[inline-code-end]