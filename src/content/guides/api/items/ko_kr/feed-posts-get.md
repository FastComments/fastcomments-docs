[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

피드의 게시물을 최신순으로 가져옵니다. 페이지네이션은 커서 기반입니다: 마지막으로 받은 게시물의 `id`를 `afterId`로 전달하여 다음 페이지를 가져옵니다.

반환된 게시물 10개당 크레딧 1개가 소요되며, 최소 1크레딧입니다.

[inline-code-attrs-start title = 'FeedPost cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 이 게시물 id 이후의 게시물을 반환합니다. 첫 페이지에서는 생략합니다. 해당 게시물이 없으면 pagination-id-not-found 오류가 발생합니다. **/
    afterId?: string
    /** 기본값은 10입니다. 최대 1000. **/
    limit?: number
    /** 이 태그가 있는 게시물만 반환합니다. 태그가 여러 개인 경우 파라미터를 반복합니다. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** 실패 시 포함됩니다. **/
    reason?: string
    /** 각 게시물은 _id 대신 id를 가집니다. **/
    feedPosts: FeedPost[]
}
[inline-code-end]