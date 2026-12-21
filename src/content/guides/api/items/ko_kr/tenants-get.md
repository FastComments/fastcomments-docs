[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 API는 귀하의 테넌트가 관리하는 테넌트들을 반환합니다.

페이지네이션은 `skip` 쿼리 파라미터를 통해 제공됩니다. 테넌트는 `100`개씩 페이지로 반환되며, `signUpDate` 및 `id` 순으로 정렬됩니다.

비용은 반환되는 테넌트 수에 따라 결정되며, 반환되는 테넌트 `10개당 1크레딧`입니다.

[inline-code-attrs-start title = 'Tenant cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

`Tenant` 객체에 `meta` 파라미터를 정의하고 일치하는 테넌트를 쿼리할 수 있습니다. 예를 들어, 키 `someKey`와 메타 값 `some-value`가 있을 때, 이 키/값 쌍으로 JSON 객체를 구성한 후 URI 인코딩하여 쿼리 파라미터로 필터링할 수 있습니다:

[inline-code-attrs-start title = 'Meta로 Tenant 조회 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 페이지네이션을 위해 건너뛸 테넌트 수입니다. **/
    skip?: number
    /** meta 파라미터로 필터링합니다. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 실패 시 포함됩니다. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]