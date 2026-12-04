[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; api-resource-header-end]

Henter opslag i et feed, nyeste først. Paginering er cursor-baseret: send `id` på det sidste opslag, du modtog, som
`afterId` for at få den næste side.

Koster én kredit per ti returnerede opslag, med et minimum på én kredit.

[inline-code-attrs-start title = 'FeedPost cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Returner opslag efter dette opslag-id. Udelad for den første side. Fejler med pagination-id-not-found, når der ikke findes et sådant opslag. **/
    afterId?: string
    /** Standard er 10. Maksimum 1000. **/
    limit?: number
    /** Returner kun opslag med disse tags. Gentag parameteren for mere end ét tag. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Inkluderet ved fejl. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Inkluderet ved fejl. **/
    reason?: string
    /** Hvert opslag har et id i stedet for _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]