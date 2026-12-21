[api-resource-header-start name = 'TenantUser'; route = 'PATCH /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由提供更新单个 `TenantUser` 的能力。

更新 `TenantUser` 有以下限制：

- `signUpDate` 不能是未来的日期。
- `locale` 必须在[支持的语言区域](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1)列表中。
- `username` 必须在整个 FastComments.com 范围内唯一。如果这有问题，我们建议改用 SSO。
- `email` 必须在整个 FastComments.com 范围内唯一。如果这有问题，我们建议改用 SSO。
- 不能更新用户的 `tenantId`。

我们可以按如下方式更新一个 `TenantUser`：

[inline-code-attrs-start title = 'TenantUser 更新 cURL 示例'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 更新请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** 当 email 或 username 被更改时，可以将此项设置为 true 以同时更新该用户的评论。这将使积分消耗翻倍。 **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 更新响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchResponse {
    status: 'success' | 'failed'
    /** 失败时返回。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** 失败时返回。 **/
    reason?: string
}
[inline-code-end]