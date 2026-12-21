[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 使用分頁，由 `page` 查詢參數提供。EmailTemplates 以每頁 `100` 筆的方式回傳，並按 `createdAt` 排序，其次按 `id` 排序。

費用取決於回傳的電子郵件範本數量，每回傳 `10` 個電子郵件範本收取 `1 credit`，最低收費為 `1`。

[inline-code-attrs-start title = 'EmailTemplate cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 要取得的頁數，從 0 開始。 **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** 失敗時包含此欄位。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時包含此欄位。 **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]