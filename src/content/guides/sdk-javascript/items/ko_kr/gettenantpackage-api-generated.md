## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 예 |  |

## 응답

반환값: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackageResponse.ts)

## 예제

[inline-code-attrs-start title = 'getTenantPackage 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "507f1f77bcf86cd799439011";
const packageId: string = "pkg_100_monthly_professional";

const response: GetTenantPackageResponse = await getTenantPackage(tenantId, packageId);

const status: APIStatus = response.status;
const tenantPackage: APITenantPackage = response.tenantPackage;

console.log(`Package ${tenantPackage.name} for tenant status: ${status}`);
[inline-code-end]