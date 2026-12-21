[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 使用分页，通过 `skip` 查询参数提供。审核员按 `createdAt` 和 `id` 排序，以每页 `100` 条的形式返回。

费用基于返回的审核员数量，每返回 `10` 个审核员消耗 `1 credit`。

[inline-code-attrs-start title = '审核员 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = '审核员请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 用于分页的需跳过的审核员数量。 **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = '审核员响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失败时包含。 **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]