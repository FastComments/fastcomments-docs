[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

此路由提供添加单个 `Tenant` 的功能。

创建 `Tenant` 有以下限制：

- 必须提供 `name`。
- 必须提供 `domainConfiguration`。
- 创建 `Tenant` 时不能提供以下值：
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` 不能是未来的日期。
- `name` 的长度不能超过 `200 个字符`。
- `email` 的长度不能超过 `300 个字符`。
- `email` 必须在 FastComments.com 的所有租户中是唯一的。
- 如果父租户没有定义有效的 `TenantPackage`，则不能创建租户。
  - 如果您的租户是通过 FastComments.com 创建的，这应该不成问题。
- 您创建的租户数量不能超过您的套餐中 `maxWhiteLabeledTenants` 定义的数目。
- 您必须指定 `tenantId` 查询参数，即您启用了白标功能的 `父租户` 的 id。
- `allowedExtensionScripts` 和 `allowedExtensionDomains` 各自的条目数不能超过 `100`。
- `allowedExtensionScripts` 中的每个 `uri` 必须是脚本的完整 `https` URL。
- `allowedExtensionDomains` 中的每个 `uri` 必须是一个域名。不接受通配符和公共 CDN。参见 <a href="/guide-extensions.html#where-extensions-can-load-from">扩展可以从哪里加载</a>。

我们可以只用几个参数就创建一个 `Tenant`：

[inline-code-attrs-start title = '创建租户 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Some Name",
	"email": "someone@someone.com",
    "domainConfiguration": [ { "domain": "somedomain.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = '创建租户请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = '创建租户响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Included on failure. **/
    reason?: string
    tenant?: Tenant; // 成功时我们返回完整创建的租户。
}
[inline-code-end]