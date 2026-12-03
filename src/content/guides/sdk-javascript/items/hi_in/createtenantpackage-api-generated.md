## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| createTenantPackageBody | CreateTenantPackageBody | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`CreateTenantPackageResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateTenantPackageResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'createTenantPackage उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5c1b2a3d4e5f6a7b8c9d0e1f';

const createTenantPackageBody: CreateTenantPackageBody = {
  packageId: 'pkg-pro-monthly',
  seats: 25,
  billingCycle: 'MONTHLY',
  priceOverride: 99.99,
  currency: 'USD',
  notes: 'Q2 मार्केटिंग अभियान के लिए अपग्रेडेड टियर'
};

const response: CreateTenantPackageResponse = await createTenantPackage(tenantId, createTenantPackageBody);

const status: APIStatus = response.status;
const tenantPackage: APITenantPackage | undefined = response.tenantPackage;

console.log(`Package creation status: ${status}`);
[inline-code-end]