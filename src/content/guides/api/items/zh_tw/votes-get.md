[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

必須透過 `urlId` 來取得投票。

費用取決於回傳的投票數量，每回傳 `1000` 筆投票收取 `1 credit`，最低收費為 `1`。

### 投票的類型

投票有三種類型：

- 已驗證投票，會套用至對應的留言。您可以透過此 API 建立這類投票。
- 已驗證投票，但**待**驗證，因此尚未套用至留言。當使用者使用 FastComments.com 的 *登入以投票* 機制時會建立這類投票。
- 匿名投票，會套用至對應的留言。這類投票會伴隨匿名留言功能一併建立。

為了減少混淆，這些投票會在 API 中以不同的清單回傳。

[inline-code-attrs-start title = 'Votes cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Votes 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Votes 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Anonymous votes, applied to their corresponding comments. **/
    appliedAnonymousVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### 匿名投票備註

請注意，透過此 API 建立的匿名投票會出現在 `appliedAuthorizedVotes` 清單中。由於它們是透過 API 使用 API 金鑰建立的，因此被視為已授權。

`appliedAnonymousVotes` 結構適用於在沒有電子郵件、API 金鑰等情況下建立的投票。