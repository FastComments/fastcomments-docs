[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 API는 `skip` 쿼리 매개변수로 제공되는 페이지네이션을 사용합니다. TenantPackage는 `createdAt` 및 `id` 순으로 정렬되어 `100`개씩 페이지 단위로 반환됩니다.

비용은 반환된 테넌트 패키지 수에 따라 결정되며, 반환된 테넌트 패키지 `10개당 1 크레딧`입니다.

[inline-code-attrs-start title = 'TenantPackage cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 페이지네이션을 위해 건너뛸 테넌트 패키지 수입니다. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 실패 시 포함됩니다. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]