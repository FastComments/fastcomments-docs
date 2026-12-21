[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 API는 `skip` 쿼리 매개변수로 제공되는 페이지네이션을 사용합니다. 중재자(Moderator)는 `createdAt` 및 `id` 순으로 정렬되어 `100`개씩 페이지 단위로 반환됩니다.

비용은 반환되는 중재자 수에 따라 결정되며, `10명당 1 크레딧`이 청구됩니다.

[inline-code-attrs-start title = '중재자 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = '중재자 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 페이지네이션을 위해 건너뛸 중재자 수. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = '중재자 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됨. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 실패 시 포함됨. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]