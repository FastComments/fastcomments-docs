[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 使用分页，由 `page` 查询参数提供。EmailTemplates 以每页 `100` 条的形式返回，按 `createdAt` 然后按 `id` 排序。

费用基于返回的邮件模板数量，每返回 `10` 个邮件模板收取 `1 credit`，最低收费为 `1`。

[inline-code-attrs-start title = 'EmailTemplate cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 要获取的页码，从 0 开始。 **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失败时包含。 **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]