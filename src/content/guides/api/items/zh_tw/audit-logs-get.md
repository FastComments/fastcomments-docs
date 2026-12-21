[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 使用分頁，由 `skip`、`limit`、`before` 和 `after` 參數提供。AuditLogs 預設以每頁 `1000` 筆回傳，最大 `limit` 為 `10000`，並按 `when` 和 `id` 排序。頁面之所以很大，是因為此端點通常用於傾印歷史記錄，而非互動式逐頁瀏覽。

每回傳 `100` 筆日誌的點數成本為 `1`。

預設情況下，您會收到一個**最新項目在前**的清單。這樣一來，您可以從 `skip=0` 開始輪詢，逐頁翻閱直到找到您最後消費的記錄。

或者，您可以按最舊在前排序，並逐頁翻閱直到沒有更多記錄。

排序可透過將 `order` 設定為 `ASC` 或 `DESC` 來完成。預設為 `DESC`。

可透過以毫秒為單位的時間戳記 `before` 和 `after` 按日期查詢。`before` 和 `after` 不包含邊界值，且兩者皆可單獨使用。

## 查找發生在某人身上的事件

每個事件都會記錄執行者(`username`、`userId`、`ip`),以及被操作的對象。`targetLabel` 是該對象的人類可讀標籤,例如 `jsmith (jsmith@example.com)`,而 `targetId` 則是其 id。當您知道某人的姓名或電子郵件但不知道其 id 時,可使用 `target` 對標籤進行不區分大小寫的子字串比對。

刪除事件會在事件發生時擷取標籤,因此在底層記錄消失後,仍可識別被移除的使用者或版主。

## 受管理的租戶

如果您的租戶管理其他租戶,請設定 `includeManagedTenants=true` 以在單一回應中回傳來自您租戶及其管理的所有租戶的事件。每筆回傳日誌的 `tenantId` 會告訴您它來自哪個租戶。

[inline-code-attrs-start title = 'AuditLog cURL 範例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog 請求結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** 最大 10000。預設為 1000。 **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** 僅限由此使用者名稱執行的事件。 **/
    username?: string
    /** 僅限來自此 IP 位址的事件。 **/
    ip?: string
    /** 僅限此類型的事件。 **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** 僅限此資源的事件,例如 User 或 Moderator。 **/
    resourceName?: string
    /** 僅限受影響對象具有此 id 的事件。 **/
    targetId?: string
    /** 對受影響對象的標籤進行不區分大小寫的子字串比對。 **/
    target?: string
    /** 同時回傳來自此租戶所管理租戶的事件。 **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog 回應結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** 失敗時包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** 失敗時包含。 **/
    reason?: string
    /** 日誌! **/
    auditLogs: AuditLog[]
}
[inline-code-end]