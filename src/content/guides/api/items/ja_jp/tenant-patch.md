[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

このAPIエンドポイントは、`id`を指定して`Tenant`を更新する機能を提供します。

`Tenant`の更新には以下の制限があります:

- 以下の値は更新できません:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate`は未来の日付にできません。
- `name`は`200文字`を超えてはいけません。
- `email`は`300文字`を超えてはいけません。
- `email`はFastComments.comの全テナントの中で一意である必要があります。
- `billingInfoValid`を`true`に設定する場合、同じリクエスト内で`billingInfo`を提供する必要があります。
- 自分自身のテナントに関連付けられた`packageId`は更新できません。
- 自分自身のテナントに関連付けられた`paymentFrequency`は更新できません。
- `allowedExtensionScripts`と`allowedExtensionDomains`はそれぞれ`100`件を超えるエントリを持てません。
- `allowedExtensionScripts`内の各`uri`は、スクリプトの完全な`https` URLである必要があります。
- `allowedExtensionDomains`内の各`uri`はドメインである必要があります。ワイルドカードや公開CDNは受け付けられません。<a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>を参照してください。

`allowedExtensionScripts`と`allowedExtensionDomains`はリスト全体を置き換えるため、保持したいエントリも含めてください。空のリストを送信するとすべて削除されます。

[inline-code-attrs-start title = 'Tenant PATCH cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 許可拡張機能 cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** 失敗時に含まれます。 **/
    reason?: string
}
[inline-code-end]