[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

此 API 端點提供透過 `id` 更新 `Tenant` 的功能。

更新 `Tenant` 有以下限制：

- 以下值不可更新：
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate` 不得為未來的日期。
- `name` 不得超過 `200 characters`。
- `email` 不得超過 `300 characters`。
- `email` 必須在 FastComments.com 的所有租戶中唯一。
- 當將 `billingInfoValid` 設為 `true` 時，必須在同一請求中提供 `billingInfo`。
- 不可更新與您自己租戶相關聯的 `packageId`。
- 不可更新與您自己租戶相關聯的 `paymentFrequency`。
- `allowedExtensionScripts` 與 `allowedExtensionDomains` 各不得超過 `100` 個條目。
- `allowedExtensionScripts` 中的每個 `uri` 必須是指令碼的完整 `https` URL。
- `allowedExtensionDomains` 中的每個 `uri` 必須是網域。不接受萬用字元與公用 CDN。請參閱<a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>。

`allowedExtensionScripts` 與 `allowedExtensionDomains` 會取代整個清單，因此請包含您想保留的條目。傳送空清單即可全部移除。

[inline-code-attrs-start title = 'Tenant PATCH cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 允許的擴充功能 cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]