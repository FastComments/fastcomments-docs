将批量任务加入队列，把评论、页面及相关记录从一个 urlId 或域名迁移到另一个。
"urlId" 迁移仅匹配精确的 urlId。"domain" 迁移会在每个 urlId 和 url 中查找并替换该值。
轮询 GET /api/v1/batch-jobs/{batchJobId}：任务完成后会包含每次迁移的结果和一个 undoId。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| migrateAPIPagesData | MigrateAPIPagesData | 否 |  |

## 响应

返回：[`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## 示例

[inline-code-attrs-start title = 'migratePages 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (migrationResponse, httpResponse) = client.migratePages(
  tenantId = "my-tenant-123",
  migrateAPIPagesData = MigrateAPIPagesData(
    pages: @["news/article-title", "blog/my-post"],
    overwritePages: true
  )
)

if httpResponse.status == "200 OK":
  if migrationResponse.isSome:
    let jobResponse = migrationResponse.get()
    echo "Migration job queued: ", jobResponse.status
else:
  echo "Migration request failed: ", httpResponse.status
[inline-code-end]