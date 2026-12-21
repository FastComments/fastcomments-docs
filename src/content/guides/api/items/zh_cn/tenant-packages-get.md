[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 使用分页，通过 `skip` 查询参数提供。TenantPackages 以每页 `100` 条的形式返回，按 `createdAt` 和 `id` 排序。

费用基于返回的租户包数量，每返回 `10` 个租户包消耗 `1 credit`。

[inline-code-attrs-start title = 'TenantPackage cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 用于分页要跳过的租户包数量。 **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** 失败时返回。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失败时返回。 **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]