## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| createTenantPackageBody | CreateTenantPackageBody | Evet |  |

## Yanıt

Döndürür: [`CreateTenantPackageResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateTenantPackageResponse.ts)

## Örnek

[inline-code-attrs-start title = 'createTenantPackage Örneği'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5c1b2a3d4e5f6a7b8c9d0e1f';

const createTenantPackageBody: CreateTenantPackageBody = {
  packageId: 'pkg-pro-monthly',
  seats: 25,
  billingCycle: 'MONTHLY',
  priceOverride: 99.99,
  currency: 'USD',
  notes: 'Q2 pazarlama kampanyası için yükseltilmiş paket'
};

const response: CreateTenantPackageResponse = await createTenantPackage(tenantId, createTenantPackageBody);

const status: APIStatus = response.status;
const tenantPackage: APITenantPackage | undefined = response.tenantPackage;

console.log(`Paket oluşturma durumu: ${status}`);
[inline-code-end]