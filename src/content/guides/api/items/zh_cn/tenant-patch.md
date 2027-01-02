[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

此 API 端点提供通过 `id` 更新 `Tenant` 的能力。

更新 `Tenant` 有以下限制：

- 以下值不可更新：
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` 不能是未来的日期。
- `name` 不能超过 `200 个字符`。
- `email` 不能超过 `300 个字符`。
- `email` 必须在 FastComments.com 的所有租户中唯一。
- 将 `billingInfoValid` 设置为 `true` 时，必须在同一请求中提供 `billingInfo`。
- 不能更新与您自己租户关联的 `packageId`。
- 不能更新与您自己租户关联的 `paymentFrequency`。
- `allowedExtensionScripts` 和 `allowedExtensionDomains` 各不能超过 `100` 条。
- `allowedExtensionScripts` 中的每个 `uri` 必须是脚本的完整 `https` URL。
- `allowedExtensionDomains` 中的每个 `uri` 必须是一个域名。不接受通配符和公共 CDN。请参阅 <a href="/guide-extensions.html#where-extensions-can-load-from">扩展可以从哪里加载</a>。

`allowedExtensionScripts` 和 `allowedExtensionDomains` 会替换整个列表，因此请包含您想保留的条目。发送空列表即可全部移除。

[inline-code-attrs-start title = 'Tenant PATCH cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 允许的扩展 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** 失败时包含。 **/
    reason?: string
}
[inline-code-end]