[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

目前您只能取得與您的帳戶關聯的所有頁面(或透過 `/by-url-id` 取得單一頁面)。如果您需要更精細的搜尋功能,請[與我們聯繫](https://fastcomments.com/auth/my-account/help)。

費用是根據傳回的頁面數量計算,每傳回 `1000` 個頁面收取 `1 credit`,最低收費為 `1`。

此端點會在單一回應中傳回所有頁面,沒有分頁。如果您需要多個頁面的留言數量,例如要在文章列表上顯示,請改用
[批次留言數量端點](/guide-comment-count-widgets.html#comment-count-apis):它可以在一次呼叫中傳回最多 2,000 個 `urlId` 值的數量,且不使用任何 API credits。

[inline-code-attrs-start title = 'Pages cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Pages 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Pages 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### 實用提示

`Comment` API 需要 `urlId`。您可以先呼叫 `Pages` API,查看您可用的 `urlId` 值的樣子。