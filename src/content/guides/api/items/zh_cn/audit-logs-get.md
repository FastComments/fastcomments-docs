[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 使用分页，由 `skip`、`limit`、`before` 和 `after` 参数提供。AuditLogs 默认以每页 `1000` 条返回，最大 `limit` 为 `10000`，按 `when` 和 `id` 排序。页面之所以较大，是因为此端点通常用于导出历史记录，而不是交互式地逐页浏览。

每返回 `100` 条日志消耗 `1` 个积分。

默认情况下，您将收到一个**最新条目在前**的列表。这样，您可以从 `skip=0` 开始轮询，逐页翻阅直到找到您已消费的最后一条记录。

或者，您也可以按最旧在前排序，并逐页翻阅直到没有更多记录。

排序可以通过将 `order` 设置为 `ASC` 或 `DESC` 来完成。默认值为 `DESC`。

可以通过 `before` 和 `after` 以毫秒时间戳按日期查询。`before` 和 `after` 不包含边界值，且两者都可以单独使用。

## 查找某人身上发生的事件

每个事件都会记录执行者（`username`、`userId`、`ip`），并单独记录被操作的对象。`targetLabel` 是该对象的人类可读标签，例如 `jsmith (jsmith@example.com)`，`targetId` 是其 id。当您知道某人的姓名或邮箱但不知道其 id 时，可以使用 `target` 对标签进行不区分大小写的子字符串匹配。

删除操作会在事件发生时捕获标签，因此在底层记录被删除后，仍然可以识别被移除的用户或版主。

## 托管租户

如果您的租户管理其他租户，请设置 `includeManagedTenants=true`，以便在同一个响应中返回您的租户及其管理的所有租户的事件。每条返回日志的 `tenantId` 会告诉您它来自哪个租户。

[inline-code-attrs-start title = 'AuditLog cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** 最大 10000。默认为 1000。 **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** 仅限此用户名执行的事件。 **/
    username?: string
    /** 仅限来自此 IP 地址的事件。 **/
    ip?: string
    /** 仅限此类型的事件。 **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** 仅限针对此资源的事件，例如 User 或 Moderator。 **/
    resourceName?: string
    /** 仅限受影响对象具有此 id 的事件。 **/
    targetId?: string
    /** 对受影响对象的标签进行不区分大小写的子字符串匹配。 **/
    target?: string
    /** 同时返回此租户所管理的租户的事件。 **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** 失败时包含。 **/
    reason?: string
    /** 日志！ **/
    auditLogs: AuditLog[]
}
[inline-code-end]