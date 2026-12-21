[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由撤销一次 [`POST /api/v1/pages/migrations`](#pages-migrations-post) 任务中的所有迁移。可通过 [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) 从已完成的迁移任务中获取 `undoId`。一个 `undoId` 可在 90 天内使用，且只能使用一次。

撤销操作与迁移一样以批处理任务的形式运行，响应中包含其 `batchJobId`。任务完成后，其 `pageMigrationUndoResult` 会报告：

- `restored`：已恢复到迁移前值的记录。
- `skipped`：因在迁移后发生了更改或已不存在而保持不变的记录。后续的编辑永远不会被覆盖。
- `notRestorable`：迁移在合并两个页面或移除重复页面反应时删除的记录。这些记录无法恢复。

迁移按从新到旧的顺序撤销，因此像 `a` 到 `b` 再到 `b` 到 `c` 这样的链会被回退到 `a`。中途失败的迁移任务仍然可以被撤销，这会撤销它在失败前所做的更改。

排队撤销操作不消耗积分。任务完成时，每恢复 `1000` 条记录消耗 `1` 个积分，最低消耗 `1` 个积分。

[inline-code-attrs-start title = '撤销页面迁移 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = '撤销页面迁移请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = '撤销页面迁移响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * 失败时返回。
     * undo-not-found (404)：没有迁移具有此 undoId，或者它已超过 90 天。
     * already-undone (409) 和 undo-in-progress (409)：该迁移已被撤销，或者其撤销操作已排队或正在运行。
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** 失败时返回。 **/
    reason?: string
    /** 传递给 GET /api/v1/batch-jobs/:id 以获取进度和结果。 **/
    batchJobId?: string
}
[inline-code-end]