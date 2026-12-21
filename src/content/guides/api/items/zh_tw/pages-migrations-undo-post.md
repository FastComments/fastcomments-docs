[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由會復原一次 [`POST /api/v1/pages/migrations`](#pages-migrations-post) 工作中的所有遷移。請透過 [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) 從已完成的遷移工作中取得 `undoId`。一個 `undoId` 可使用 90 天，且只能使用一次。

復原作業以批次工作的形式執行，與遷移相同，回應中會包含其 `batchJobId`。工作完成後，其 `pageMigrationUndoResult` 會回報：

- `restored`：已恢復為遷移前值的記錄。
- `skipped`：因遷移後有變更或已不存在而保持原樣的記錄。之後的編輯絕不會被覆寫。
- `notRestorable`：遷移在合併兩個頁面或移除重複頁面反應時刪除的記錄。這些記錄無法恢復。

遷移會從最新的開始反向復原，因此像 `a` 到 `b` 再到 `b` 到 `c` 這樣的鏈會一路回溯到 `a`。中途失敗的遷移工作仍然可以被復原，這會撤銷它在失敗前所做的變更。

排入復原佇列不花費任何費用。工作完成時，每恢復 `1000` 筆記錄花費 `1` 點額度，最低為 `1` 點。

[inline-code-attrs-start title = '復原頁面遷移 cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = '復原頁面遷移請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = '復原頁面遷移回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * 失敗時包含。
     * undo-not-found (404)：沒有遷移具有此 undoId，或它已超過 90 天。
     * already-undone (409) 與 undo-in-progress (409)：該遷移已被復原，或其復原作業已排入佇列或正在執行。
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** 失敗時包含。 **/
    reason?: string
    /** 傳給 GET /api/v1/batch-jobs/:id 以取得進度與結果。 **/
    batchJobId?: string
}
[inline-code-end]