## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| createTenantPackageBody | CreateTenantPackageBody | Tak |  |

## Odpowiedź

Zwraca: [`CreateTenantPackageResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateTenantPackageResponse.ts)

## Przykład

[inline-code-attrs-start title = 'Przykład createTenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5c1b2a3d4e5f6a7b8c9d0e1f';

const createTenantPackageBody: CreateTenantPackageBody = {
  packageId: 'pkg-pro-monthly',
  seats: 25,
  billingCycle: 'MONTHLY',
  priceOverride: 99.99,
  currency: 'USD',
  notes: 'Podwyższony plan dla kampanii marketingowej Q2'
};

const response: CreateTenantPackageResponse = await createTenantPackage(tenantId, createTenantPackageBody);

const status: APIStatus = response.status;
const tenantPackage: APITenantPackage | undefined = response.tenantPackage;

console.log(`Status tworzenia pakietu: ${status}`);
[inline-code-end]