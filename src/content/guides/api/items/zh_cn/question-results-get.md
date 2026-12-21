[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由每次最多返回 1000 个 `QuestionResults` 对象，并支持分页。每 100 个对象消耗 1 个积分。结果按 `createdAt` 升序排序。您可以通过各种参数进行筛选。

[inline-code-attrs-start title = 'QuestionResults 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 用于分页。从 0 开始。 **/
    skip?: number
    /** 用于分页。 **/
    limit?: number
    /** 获取特定页面的结果。 **/
    urlId?: string
    /** 获取特定用户的结果。 **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** 失败时返回。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失败时返回。 **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]