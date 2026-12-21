[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此路由将评论和页面从一个 `urlId` 或域名移动到另一个，与仪表盘中的[域名迁移工具](/guide-migrations.html#migrating-domains)相同。每次请求最多可发送 100 个迁移。它们按给定顺序执行，因此先 `a` 到 `b`，再 `b` 到 `c` 是可行的。

每个迁移都有一个 `type`：

- `urlId` 移动 `urlId` 与 `from` 完全匹配的页面。`post-1` 不会匹配 `post-10`。
- `domain` 会在每个 `urlId` 和 `url` 中查找并替换 `from`，并更新每条评论的 `domain`。两个值都必须是域名，例如 `old.example.com`。

评论、页面、页面反应、投票、通知和订阅都会一起移动。如果 `to` 处已存在页面，则两个页面会被合并。

迁移作为批处理任务运行。响应中包含一个 `batchJobId`。轮询 [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) 以跟踪其进度。任务完成后，每个迁移都有一个结果，以及一个 `undoId`，你可以在 90 天内将其传递给 [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post)。

请求在入队之前会进行验证。如果任何迁移无效，整个请求将以 `422` 失败，并且不会执行任何操作。

将迁移加入队列不消耗任何费用。任务完成时，每迁移 `1000` 条评论消耗 `1` 个积分，最低为 `1`。

[inline-code-attrs-start title = '页面迁移 cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = '页面迁移请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** 按给定顺序执行。最多 100 个。 **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** 最多 1000 个字符。会移除首尾空白。 **/
    from: string
    /** 必须与 "from" 不同。最多 1000 个字符。 **/
    to: string
    /** "urlId" 仅匹配完全相同的 urlId。"domain" 会在每个 urlId 和 url 中查找并替换该值。 **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = '页面迁移响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** 失败时包含。对于 invalid-migration，此字段指明第一个无效迁移的索引。 **/
    reason?: string
    /** 传递给 GET /api/v1/batch-jobs/:id 以获取进度和结果。 **/
    batchJobId?: string
}
[inline-code-end]

#### 注意事项

- 同一租户的任务一次只运行一个，按先进先出顺序。第二个迁移会等待第一个完成。
- 使用新的 `urlId` 调用 `PATCH /api/v1/pages/:id` 只会更改页面本身，而不会移动其评论。请使用此路由来移动页面的评论。