[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 使用分頁，由 `skip` 查詢參數提供。版主以每頁 `100` 筆的方式返回，並按 `createdAt` 和 `id` 排序。

費用根據返回的版主數量計算，每返回 `10` 位版主收取 `1 credit`。

[inline-code-attrs-start title = '版主 cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = '版主請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 用於分頁時要跳過的版主數量。 **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = '版主回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** 失敗時包含此欄位。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時包含此欄位。 **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]