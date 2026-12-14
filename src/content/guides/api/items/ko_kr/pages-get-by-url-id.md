[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

개별 페이지는 해당하는 `urlId`로 조회할 수 있습니다. 이는 페이지 제목이나 댓글 수를 확인할 때 유용합니다.

여러 페이지의 댓글 수를 한 번에 가져오려면 [벌크 댓글 수 엔드포인트](/guide-comment-count-widgets.html#comment-count-apis)를 사용하세요. 이 엔드포인트는 한 번의 호출로 최대 2,000개의 `urlId` 값을 처리할 수 있습니다.

[inline-code-attrs-start title = 'URL ID로 페이지 조회 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'URL ID로 페이지 조회 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'URL ID로 페이지 조회 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### 유용한 팁

`urlId`와 같은 값은 URI 인코딩을 하는 것을 잊지 마세요.