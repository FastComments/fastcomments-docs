[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

현재는 귀하의 계정에 연결된 모든 페이지(또는 `/by-url-id`를 통해 단일 페이지)만 가져올 수 있습니다. 더 세밀한 검색이 필요하시면 [저희에게 문의해 주세요](https://fastcomments.com/auth/my-account/help).

비용은 반환되는 페이지 수에 따라 결정되며, 반환되는 페이지 `1,000개당 1크레딧`, 최소 `1`크레딧이 청구됩니다.

이 엔드포인트는 페이지네이션 없이 모든 페이지를 한 번의 응답으로 반환합니다. 예를 들어 아티클 목록에 표시하기 위해 여러 페이지의 댓글 수가 필요한 경우에는 대신 [벌크 댓글 수 엔드포인트](/guide-comment-count-widgets.html#comment-count-apis)를 사용하세요. 이 엔드포인트는 한 번의 호출로 최대 2,000개의 `urlId` 값에 대한 댓글 수를 반환하며 API 크레딧을 사용하지 않습니다.

[inline-code-attrs-start title = 'Pages cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Pages 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Pages 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 실패 시 포함됩니다. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### 유용한 팁

`Comment` API에는 `urlId`가 필요합니다. 사용 가능한 `urlId` 값이 어떤 형태인지 확인하려면 먼저 `Pages` API를 호출해 보세요.