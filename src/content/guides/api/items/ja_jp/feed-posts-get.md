[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

フィード内の投稿を新しい順に取得します。ページネーションはカーソルベースです。最後に受け取った投稿の `id` を `afterId` として渡すことで、次のページを取得できます。

返された投稿10件ごとに1クレジットがかかり、最低1クレジットです。

[inline-code-attrs-start title = 'FeedPost cURLの例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** この投稿IDより後の投稿を返します。最初のページでは省略します。該当する投稿が存在しない場合は pagination-id-not-found で失敗します。 **/
    afterId?: string
    /** デフォルトは10です。最大1000。 **/
    limit?: number
    /** これらのタグを持つ投稿のみを返します。複数のタグを指定する場合はパラメータを繰り返してください。 **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** 失敗時に含まれます。 **/
    reason?: string
    /** 各投稿には _id の代わりに id が含まれます。 **/
    feedPosts: FeedPost[]
}
[inline-code-end]