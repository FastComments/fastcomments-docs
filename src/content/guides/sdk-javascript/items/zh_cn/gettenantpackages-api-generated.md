## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| skip | number | 否 |  |

## 响应

返回：[`GetTenantPackagesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackagesResponse.ts)

## 示例

[inline-code-attrs-start title = 'getTenantPackages 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1b2c3d4e5f678901234567';
const skip: number = 0;

const response: GetTenantPackagesResponse = await getTenantPackages(tenantId, skip);

const status: APIStatus = response.status;
const firstPackage: APITenantPackage = response.packages[0];

console.log(`Status: ${status.code}`);
console.log(`Package name: ${firstPackage.name}, monthly price: ${firstPackage.priceMonthlyCents}`);
[inline-code-end]