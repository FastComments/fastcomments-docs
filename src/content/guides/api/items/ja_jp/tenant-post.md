[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

このルートは、単一の `Tenant` を追加する機能を提供します。

`Tenant` の作成には以下の制限があります:

- `name` は必須です。
- `domainConfiguration` は必須です。
- `Tenant` の作成時に以下の値は指定できません:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- `signUpDate` は未来の日付にできません。
- `name` は `200文字` を超えてはいけません。
- `email` は `300文字` を超えてはいけません。
- `email` は FastComments.com の全テナント間で一意である必要があります。
- 親テナントに有効な `TenantPackage` が定義されていない場合、テナントを作成できません。
  - テナントが FastComments.com 経由で作成されたものであれば、これは問題にならないはずです。
- パッケージの `maxWhiteLabeledTenants` で定義された数を超えるテナントは作成できません。
- ホワイトラベリングが有効な `親テナント` の ID である `tenantId` クエリパラメータを指定する必要があります。
- `allowedExtensionScripts` と `allowedExtensionDomains` はそれぞれ `100` 件を超えるエントリを持てません。
- `allowedExtensionScripts` 内の各 `uri` は、スクリプトの完全な `https` URL である必要があります。
- `allowedExtensionDomains` 内の各 `uri` はドメインである必要があります。ワイルドカードや公開 CDN は受け付けられません。詳細は <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a> を参照してください。

少数のパラメータだけで `Tenant` を作成できます:

[inline-code-attrs-start title = 'Tenant 作成 cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Tenant 作成リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant 作成レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Included on failure. **/
    reason?: string
    tenant?: Tenant; // 成功時には作成された完全なテナントを返します。
}
[inline-code-end]