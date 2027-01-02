[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

이 API 엔드포인트는 `id`를 통해 `Tenant`를 업데이트하는 기능을 제공합니다.

`Tenant`를 업데이트할 때는 다음과 같은 제한 사항이 있습니다:

- 다음 값들은 업데이트할 수 없습니다:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- `signUpDate`는 미래의 날짜일 수 없습니다.
- `name`은 `200자`를 초과할 수 없습니다.
- `email`은 `300자`를 초과할 수 없습니다.
- `email`은 FastComments.com의 모든 테넌트에서 고유해야 합니다.
- `billingInfoValid`를 `true`로 설정하는 경우, 동일한 요청에서 `billingInfo`를 제공해야 합니다.
- 자신의 테넌트에 연결된 `packageId`는 업데이트할 수 없습니다.
- 자신의 테넌트에 연결된 `paymentFrequency`는 업데이트할 수 없습니다.
- `allowedExtensionScripts`와 `allowedExtensionDomains`는 각각 `100`개 이하의 항목만 가질 수 있습니다.
- `allowedExtensionScripts`의 각 `uri`는 스크립트의 전체 `https` URL이어야 합니다.
- `allowedExtensionDomains`의 각 `uri`는 도메인이어야 합니다. 와일드카드와 공개 CDN은 허용되지 않습니다. <a href="/guide-extensions.html#where-extensions-can-load-from">확장 프로그램이 로드될 수 있는 위치</a>를 참조하세요.

`allowedExtensionScripts`와 `allowedExtensionDomains`는 전체 목록을 대체하므로, 유지하려는 항목을 모두 포함해야 합니다. 모두 제거하려면 빈 목록을 보내세요.

[inline-code-attrs-start title = 'Tenant PATCH cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 허용 확장 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** 실패 시 포함됩니다. **/
    reason?: string
}
[inline-code-end]