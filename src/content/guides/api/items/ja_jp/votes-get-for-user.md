[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

特定の `urlId` に対してユーザーが残した投票を取得できます。FastComments.com または `SSO User` のいずれかの `userId` を指定します。

コストは返された投票数に基づき、返された投票 `1,000件あたり1クレジット`、最低 `1` クレジットです。

これは、ユーザーがコメントに投票したかどうかを表示したい場合に便利です。コメントを取得する際に、同じ `urlId` でこのAPIをユーザー向けに同時に呼び出すだけです。

匿名投票を使用している場合は、代わりに `anonUserId` を渡してください。

[inline-code-attrs-start title = 'ユーザーの投票を取得する cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = '匿名ユーザーの投票を取得する cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

匿名投票は `appliedAuthorizedVotes` リストに表示されることに注意してください。これらはAPIキーを使ってAPI経由で作成されたため、承認済みとみなされます。

[inline-code-attrs-start title = 'Votes For User リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Votes For User レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]