[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由可將留言與頁面從一個 `urlId` 或網域移動到另一個，效果與儀表板中的[網域遷移工具](/guide-migrations.html#migrating-domains)相同。每個請求最多可傳送 100 個遷移。它們會按給定的順序執行，因此先 `a` 到 `b` 再 `b` 到 `c` 是可行的。

每個遷移都有一個 `type`：

- `urlId` 會移動 `urlId` 與 `from` 完全相符的頁面。`post-1` 不會符合 `post-10`。
- `domain` 會在每個 `urlId` 與 `url` 中尋找並取代 `from`，並更新每則留言的 `domain`。兩個值都必須是網域，例如 `old.example.com`。

留言、頁面、頁面反應、投票、通知與訂閱都會一併移動。如果 `to` 處已存在頁面，兩個頁面將被合併。

遷移會以批次工作方式執行。回應中包含一個 `batchJobId`。輪詢 [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) 以追蹤其進度。工作完成後，每個遷移都會有一個結果，以及一個 `undoId`，您可以在 90 天內將其傳遞給 [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post)。

請求會在排入佇列前先進行驗證。如果任何遷移無效，整個請求將以 `422` 失敗，且不會執行任何操作。

排入遷移佇列不需任何費用。工作完成時，每遷移 `1000` 則留言收費 `1` 個點數，最低收費為 `1`。

[inline-code-attrs-start title = '頁面遷移 cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = '頁面遷移請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** 按給定順序執行。最多 100 個。 **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** 最多 1000 個字元。會移除前後空白。 **/
    from: string
    /** 必須與 "from" 不同。最多 1000 個字元。 **/
    to: string
    /** "urlId" 僅符合完全相同的 urlId。"domain" 會在每個 urlId 與 url 中尋找並取代該值。 **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = '頁面遷移回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** 失敗時包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** 失敗時包含。對於 invalid-migration，此值指出第一個無效遷移的索引。 **/
    reason?: string
    /** 傳遞給 GET /api/v1/batch-jobs/:id 以取得進度與結果。 **/
    batchJobId?: string
}
[inline-code-end]

#### 備註

- 同一租用戶的工作會一次執行一個，先進先出。第二個遷移會等待第一個完成。
- 使用新的 `urlId` 呼叫 `PATCH /api/v1/pages/:id` 只會變更頁面本身，不會變更其留言。請使用此路由來移動頁面的留言。