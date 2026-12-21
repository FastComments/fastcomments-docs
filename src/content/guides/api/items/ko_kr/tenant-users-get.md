[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 API는 `skip` 쿼리 매개변수로 제공되는 페이지네이션을 사용합니다. TenantUser는 `signUpDate`, `username`, `id` 순으로 정렬되어 `100`개씩 페이지 단위로 반환됩니다.

비용은 반환되는 테넌트 사용자 수에 기반하며, 반환되는 테넌트 사용자 `10명당 1 크레딧`의 비용이 듭니다.

[inline-code-attrs-start title = 'TenantUser cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 페이지네이션을 위해 건너뛸 테넌트 사용자 수. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됨. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 실패 시 포함됨. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]