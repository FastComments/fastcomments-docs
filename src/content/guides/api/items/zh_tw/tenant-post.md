[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

此路由提供新增單一 `Tenant` 的功能。

建立 `Tenant` 有以下限制：

- 必須提供 `name`。
- 必須提供 `domainConfiguration`。
- 建立 `Tenant` 時不可提供以下值：
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` 不可為未來的日期。
- `name` 不得超過 `200 characters`。
- `email` 不得超過 `300 characters`。
- `email` 必須在 FastComments.com 的所有租戶中是唯一的。
- 若父租戶未定義有效的 `TenantPackage`，則無法建立租戶。
  - 若您的租戶是透過 FastComments.com 建立的，這應該不會是問題。
- 建立的租戶數量不得超過您方案中 `maxWhiteLabeledTenants` 定義的數量。
- 您必須指定 `tenantId` 查詢參數，即您已啟用白標功能的 `parent tenant` 的 id。
- `allowedExtensionScripts` 和 `allowedExtensionDomains` 各不得超過 `100` 個項目。
- `allowedExtensionScripts` 中的每個 `uri` 必須是腳本的完整 `https` URL。
- `allowedExtensionDomains` 中的每個 `uri` 必須是網域。不接受萬用字元和公用 CDN。請參閱<a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>。

我們只需幾個參數即可建立 `Tenant`：

[inline-code-attrs-start title = 'Tenant 建立 cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Tenant 建立請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant 建立回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Included on failure. **/
    reason?: string
    tenant?: Tenant; // We return the complete created tenant on success.
}
[inline-code-end]