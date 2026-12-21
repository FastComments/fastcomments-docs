[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

投票は `urlId` によって取得する必要があります。

コストは返される投票数に基づいており、返された投票 `1000件あたり1クレジット`、最低でも `1` クレジットがかかります。

### 投票の種類

投票には3つの種類があります:

- 認証済み投票。対応するコメントに適用されます。このAPIを通じて作成できます。
- 認証済み投票のうち、検証が**保留中**のため、まだコメントに適用されていないもの。これらはユーザーがFastComments.comの*ログインして投票*メカニズムを使用した際に作成されます。
- 匿名投票。対応するコメントに適用されます。これらは匿名コメントと共に作成されます。

混乱を避けるため、これらはAPIで別々のリストとして返されます。

[inline-code-attrs-start title = '投票のcURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = '投票リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = '投票レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** 失敗時に含まれます。 **/
    reason?: string
    /** 認可され、検証済みで、対応するコメントに適用された投票。 **/
    appliedAuthorizedVotes: Vote[]
    /** 対応するコメントに適用された匿名投票。 **/
    appliedAnonymousVotes: Vote[]
    /** 検証待ちで、まだ対応するコメントに適用されていない投票。 **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### 匿名投票に関する注意

このAPIを通じて作成された匿名投票は、`appliedAuthorizedVotes` リストに表示されることに注意してください。これらはAPIキーを使ってAPI経由で作成されたため、認可されたものとみなされます。

`appliedAnonymousVotes` 構造は、メールアドレスやAPIキーなどなしで作成された投票のためのものです。