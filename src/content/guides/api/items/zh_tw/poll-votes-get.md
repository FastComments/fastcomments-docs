[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

列出某個投票計數背後的個別選票，由舊到新排列。每回傳 100 筆選票消耗 1 個點數。

投票屬於某則留言，因此選票一次只能讀取一個投票，且必須提供 `commentId`。可進一步使用 `voterId` 縮小範圍以查詢某人的投票方式，或使用 `optionId` 列出選擇某個選項的所有人。

每次呼叫最多回傳 1000 筆選票。請使用 `skip` 進行分頁以取得更多資料。

投票的 `privacy` 設定會被遵守：匿名投票的選票無法被讀取，請求會失敗並回傳 `poll-anonymous`。詳情請參閱 `PollVote` 結構。

[inline-code-attrs-start title = 'PollVotes Get cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### 統計各選項的票數

您不必自行加總這些選票來取得結果——投票本身已帶有計數。請改用 `GET /api/v1/polls/:commentId` 讀取投票，並在需要知道誰投了票時使用此 API。

### 頁面上的所有投票

沒有整頁的選票列表。若要報告整個頁面的資料，請先使用 `GET /api/v1/comments` 取得該頁的留言，其中會回傳每則留言的投票及其計數，然後再讀取您關注的投票之選票。