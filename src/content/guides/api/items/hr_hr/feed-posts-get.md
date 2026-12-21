[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dohvaća objave u feedu, od najnovijih. Paginacija se temelji na kursoru: proslijedite `id` posljednje primljene objave kao
`afterId` da biste dobili sljedeću stranicu.

Košta jedan kredit na svakih deset vraćenih objava, s minimumom od jednog kredita.

[inline-code-attrs-start title = 'FeedPost cURL primjer'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost struktura zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Return posts after this post id. Omit for the first page. Fails with pagination-id-not-found when there is no such post. **/
    afterId?: string
    /** Defaults to 10. Maximum 1000. **/
    limit?: number
    /** Only return posts with these tags. Repeat the parameter for more than one tag. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost struktura odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Included on failure. **/
    reason?: string
    /** Each post has an id instead of _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]